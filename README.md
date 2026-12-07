# Pemodelan 3D Flash-off dan Rainout pada Pelepasan LNG

Notebook Python untuk mensimulasikan pelepasan LNG bertekanan dari lubang kebocoran, mencakup **flash-off** (penguapan seketika), pembentukan **aerosol**, dan **rainout** (droplet cair yang jatuh ke tanah) dalam ruang **tiga dimensi**. Hasilnya berupa neraca massa, lintasan droplet, dan peta sebaran rainout di permukaan tanah.

> **File utama:** ['3D_Flashoff_and_Rainout_LNG'](3D_Flashoff_and_Rainout_LNG.ipynb)
> Notebook ini dapat langsung dijalankan di **Google Colab**.

---

## Daftar Isi

1. [Latar belakang](#1-latar-belakang)
2. [Fitur utama](#2-fitur-utama)
3. [Cara menjalankan](#3-cara-menjalankan)
4. [Sistem koordinat](#4-sistem-koordinat)
5. [Struktur notebook](#5-struktur-notebook)
6. [Landasan teori dan persamaan](#6-landasan-teori-dan-persamaan)
7. [Parameter input](#7-parameter-input)
8. [Keluaran model](#8-keluaran-model)
9. [Validasi](#9-validasi)
10. [Contoh penggunaan](#10-contoh-penggunaan)
11. [Batasan model](#11-batasan-model)
12. [Referensi](#12-referensi)

---

## 1. Latar belakang

Ketika LNG (Liquefied Natural Gas) yang disimpan pada suhu di atas titik didih normalnya bocor ke atmosfer, sebagian cairan langsung menguap (*flash-off*). Sisanya terpecah menjadi droplet halus. Droplet tersebut dapat:

- **menguap di udara** dan menjadi bagian dari awan gas/aerosol,
- **tetap melayang** sebagai aerosol, atau
- **jatuh ke tanah** (*rainout*) dan membentuk genangan cairan (*pool*).

Seberapa banyak massa yang menjadi rainout, dan di mana jatuhnya, menentukan ukuran awan gas serta lokasi pool. Kedua hal ini penting dalam analisis konsekuensi dan keselamatan proses.

Metode buku hanya memberikan estimasi fraksi rainout secara global. Notebook ini menambahkan **model Lagrangian Monte Carlo 3D**, sehingga posisi jatuh tiap droplet, pengaruh arah semburan, kecepatan angin, dan ukuran droplet dapat dilihat secara spasial.

## 2. Fitur utama

- Perhitungan **laju alir dua fase** melalui lubang (model homogen, Pers. 6.5, atau korelasi Fletcher, Pers. 6.6).
- Perhitungan **fraksi flash** (Pers. 6.7), **massa awan** (Pers. 6.8), dan **volume awan** (Pers. 6.9).
- Simulasi ribuan *parcel* droplet dengan **distribusi ukuran lognormal** (stratified, massa tiap parcel sama).
- Pengaturan arah semburan 3D: **sudut elevasi (θ)**, **azimut terhadap angin (ψ)**, dan **kerucut semprotan** (*spray half-angle*).
- Medan gas semburan yang meluruh seperti jet turbulen, ditambah **profil angin power-law**.
- **Fluktuasi turbulen 3D** (proses Ornstein–Uhlenbeck) sehingga sebaran lateral (arah y) muncul secara alami.
- **Drag** (korelasi Schiller–Naumann), **gravitasi**, dan **penguapan droplet** yang dibatasi perpindahan panas.
- **Peta beban rainout** (kg/m²) di bidang x–y, termasuk luas area yang memuat 90% massa.
- **Analisis sensitivitas 2D**: azimut semburan × kecepatan angin.
- **Validasi** terhadap Contoh 6-4 dan 6-5 pada buku acuan, lengkap dengan `assert`.

## 3. Cara menjalankan

### Opsi A: Google Colab (disarankan)

1. Buka file `.ipynb` di Google Colab (*File → Upload notebook*, atau buka langsung dari GitHub).
2. Pilih **Runtime → Run all**.

Semua library yang dibutuhkan sudah tersedia di Colab.

### Opsi B: Lokal

```bash
git clone <url-repository-anda>
cd <nama-repository>

pip install numpy scipy pandas matplotlib jupyter
jupyter notebook lng_flashoff_rainout_3D.ipynb
```

**Kebutuhan:** Python 3.8 atau lebih baru dengan `numpy`, `scipy`, `pandas`, dan `matplotlib`.

> Jalankan sel secara berurutan dari atas. Sel-sel di Bagian 1 sampai 5 hanya mendefinisikan data dan fungsi, sedangkan hasil muncul di Bagian 6 sampai 8.

## 4. Sistem koordinat

| Sumbu | Arti |
|-------|------|
| **x** | Searah angin |
| **y** | Tegak lurus angin (*crosswind*) |
| **z** | Ketinggian dari tanah |

Titik bocor berada di **(0, 0, z₀)**. Angin diasumsikan bertiup searah sumbu **+x**.

Sudut semburan:

- **θ** (`theta_deg`): elevasi. 0° berarti horizontal, nilai positif mengarah ke atas.
- **ψ** (`psi_deg`): azimut terhadap arah angin. 0° berarti searah angin, 90° tegak lurus angin, 180° berlawanan angin.

## 5. Struktur notebook

| Bagian | Isi |
|:------:|-----|
| – | Judul, deskripsi, dan *import* library |
| **1** | **Data input**: kelas `FluidProps` (sifat fluida) dan `Scenario` (skenario), serta tabel Fletcher |
| **2** | **Model buku**: tekanan uap metana, fraksi flash, fraksi aerosol, massa/volume awan, laju alir |
| **3** | **Simulasi droplet 3D**: integrasi Lagrangian vektor untuk semua parcel |
| **4** | **Menjalankan skenario** (`run_case`) dan statistik jejak rainout |
| **5** | **Visualisasi**: lintasan 3D, tiga tampak, peta rainout, neraca massa, sensitivitas |
| **6** | **Validasi** terhadap Contoh 6-4 dan 6-5 |
| **7** | **Menjalankan simulasi LNG 3D** dan menampilkan hasil |
| **8** | **Sensitivitas 2D** azimut semburan × kecepatan angin |
| – | Catatan batasan model |

### Fungsi-fungsi penting

| Fungsi | Kegunaan |
|--------|----------|
| `psat_methane(T)` | Tekanan uap jenuh metana (Antoine, data NIST) |
| `flash_fraction(Cp, dHv, T1, T2)` | Fraksi flash, Pers. (6.7) |
| `entrained_fraction(phi)` | Fraksi aerosol *e* (= φ jika φ < 0,5; selain itu 1 − φ) |
| `book_cloud(...)` | Massa dan volume awan serta rainout menurut aturan buku |
| `release_rate(props, scn, phi)` | Laju alir dua fase, kecepatan keluar (u₀), dan tekanan |
| `air_props(T, P)` | Sifat udara (densitas, viskositas, konduktivitas termal, Pr) |
| `jet_unit_vector(scn)` | Vektor arah semburan dari θ dan ψ |
| `sample_spray_directions(...)` | Arah awal parcel secara acak di dalam kerucut semprotan |
| `simulate_3d(props, scn, jet)` | **Inti simulasi** Lagrangian Monte Carlo 3D |
| `footprint_stats(...)` | Peta beban rainout, luas area 90%, pusat massa, sebaran |
| `run_case(props, scn)` | Fungsi pembungkus: menjalankan seluruh alur perhitungan |
| `plot_3d`, `plot_three_views`, `plot_footprint`, `plot_balance`, `plot_sensitivity` | Fungsi visualisasi |

## 6. Landasan teori dan persamaan

Dasar model buku: **Process Systems Risk Management, Vol. 6, Bab 6**.

### 6.1 Metode buku

| Besaran | Persamaan |
|---------|-----------|
| Laju alir dua fase (homogen) | Pers. (6.5): $G = C_d\sqrt{2\rho_{mix}\,\Delta P}$ |
| Laju alir (Fletcher, pipa ≤ 750 mm) | Pers. (6.6) dan Tabel 6-5 |
| Fraksi flash | Pers. (6.7): $\varphi = 1-\exp\!\left[-\dfrac{C_p}{\Delta H_v}(T_1-T_b)\right]$ |
| Massa awan | Pers. (6.8): $W_{cloud}=(e+\varphi)\,W_0$ |
| Volume awan | Pers. (6.9) |
| Rainout (aturan buku) | $1-\varphi-e$ |

dengan densitas campuran $\rho_{mix}=\left[\varphi/\rho_v+(1-\varphi)/\rho_l\right]^{-1}$.

### 6.2 Model Lagrangian Monte Carlo 3D

Untuk setiap parcel dengan diameter $d$ (dan $s=d^2$):

- **Kecepatan gas** di sekitar droplet:
  $\mathbf{u}_g = u_0\min(1,\,6.2\,d_{eff}/r)\,\mathbf{e}_{jet} + (u_w(z),0,0) + \mathbf{u}'$
  Gas semburan meluruh terhadap jarak $r$ dari lubang. Angin mengikuti profil power-law $u_w(z)=u_{ref}\,(z/10)^{p}$.
- **Fluktuasi turbulen** $\mathbf{u}'$: proses Ornstein–Uhlenbeck dengan $\sigma = I_t\,(u_{jet}+u_w)$ dan skala waktu $T_L \approx 0.2\,r/u_{jet}$.
- **Drag** (skema eksponensial yang stabil untuk droplet kecil):
  $\mathbf{v}^{n+1}=\mathbf{u}_g+(\mathbf{v}^n-\mathbf{u}_g)\,e^{-f\Delta t/\tau}+\mathbf{v}_{set}\left(1-e^{-f\Delta t/\tau}\right)$
  dengan $f = 1+0.15\,Re^{0.687}$ (Schiller–Naumann) dan $\tau=\rho_l d^2/(18\mu)$.
- **Penguapan** droplet (hukum-d², dibatasi perpindahan panas):
  $\dfrac{ds}{dt} = -\dfrac{4\,Nu\,k_{air}\,(T_{amb}-T_b)}{\rho_l\,\Delta H_v}$
- **Distribusi ukuran**: lognormal dengan MMD `d_mmd` dan simpangan baku geometrik `sigma_g`, disampel secara *stratified* sehingga tiap parcel membawa massa awal yang sama.

### 6.3 Status akhir parcel

| Kode | Status | Arti |
|:----:|--------|------|
| 0 | terbang | Masih bergerak (hanya selama simulasi berjalan) |
| 1 | **rainout** | Menyentuh tanah (z = 0), droplet masih cair |
| 2 | **menguap** | Diameter turun di bawah `D_CUT` (10 µm), dianggap sudah menguap |
| 3 | **melayang** | Masih di udara saat `T_MAX` (60 s) tercapai, dihitung sebagai aerosol |

Massa yang tersisa saat mendarat dihitung dari rasio $(d/d_0)^3$.

## 7. Parameter input

Semua parameter diubah melalui kelas `FluidProps` dan `Scenario` pada **Bagian 1** (dan dipakai pada **Bagian 7**).

### 7.1 Sifat fluida (`FluidProps`): default LNG ≈ metana murni

| Parameter | Default | Satuan | Keterangan |
|-----------|:-------:|:------:|------------|
| `M` | 16,04 | kg/kmol | Massa molekul |
| `Tb` | 111,7 | K | Titik didih normal |
| `dHv` | 510 | kJ/kg | Panas laten penguapan pada Tb |
| `Cp` | 3,5 | kJ/kg·K | Kalor jenis cairan |
| `rho_l` | 422 | kg/m³ | Densitas cair |
| `rho_v` | 1,82 | kg/m³ | Densitas uap pada Tb, 1 atm |

### 7.2 Skenario (`Scenario`)

**Sumber**

| Parameter | Default | Satuan | Keterangan |
|-----------|:-------:|:------:|------------|
| `T1` | 125 | K | Suhu penyimpanan |
| `P1` | `None` | Pa abs | Tekanan penyimpanan. `None` berarti Psat(T1) + head cairan |
| `h_liq` | 5 | m | Tinggi cairan di atas lubang |
| `Pc` | `None` | Pa | Tekanan choke. `None` berarti tekanan atmosfer |
| `d_hole` | 0,025 | m | Diameter lubang |
| `flow_model` | `"homogen"` | – | `"homogen"` (6.5) atau `"fletcher"` (6.6) |
| `L_pipe_mm` | 100 | mm | Panjang pipa (hanya model Fletcher, ≤ 750) |
| `Cd` | 0,61 | – | Koefisien discharge |
| `inventory` | 10.000 | kg | Massa total yang dilepas (W₀) |

**Geometri semburan 3D**

| Parameter | Default | Satuan | Keterangan |
|-----------|:-------:|:------:|------------|
| `z0` | 1,0 | m | Tinggi lubang dari tanah |
| `theta_deg` | 0 | ° | Elevasi semburan |
| `psi_deg` | 0 | ° | Azimut semburan terhadap arah angin |
| `spray_half_angle_deg` | 10 | ° | Setengah sudut kerucut semprotan |

**Atmosfer**

| Parameter | Default | Satuan | Keterangan |
|-----------|:-------:|:------:|------------|
| `T_amb` | 288,15 | K | Suhu udara |
| `P_amb` | 101.325 | Pa | Tekanan udara |
| `u_ref` | 3,0 | m/s | Kecepatan angin pada ketinggian 10 m |
| `p_exp` | 0,15 | – | Eksponen profil angin |
| `turb_int` | 0,10 | – | Intensitas turbulensi (σᵤ/U) |

**Droplet dan numerik**

| Parameter | Default | Satuan | Keterangan |
|-----------|:-------:|:------:|------------|
| `d_mmd` | 500×10⁻⁶ | m | Mass median diameter droplet. **Parameter paling sensitif** |
| `sigma_g` | 2,0 | – | Simpangan baku geometrik distribusi ukuran |
| `n_parcel` | 3000 | – | Jumlah parcel Monte Carlo |
| `dt` | 0,005 | s | Langkah waktu awal (diperbesar 4× setelah t = 3 s) |
| `seed` | 42 | – | *Random seed* agar hasil dapat direproduksi |

Konstanta global: `D_CUT` = 10 µm (batas droplet dianggap menguap) dan `T_MAX` = 60 s (waktu simulasi maksimum).

## 8. Keluaran model

Setelah menjalankan **Bagian 7**, notebook menampilkan:

**Ringkasan numerik**

- Kondisi sumber: T₁, P₁, Pc, densitas campuran, fluks massa G, laju alir ṁ, dan kecepatan keluar u₀.
- Fraksi flash φ.
- **Metode buku**: *e*, massa awan, volume awan, massa rainout.
- **Monte Carlo 3D**: persentase dan massa untuk `flash`, `evap_flight` (menguap saat terbang), `aerosol`, dan `rainout`.
- **Statistik jejak rainout**: pusat massa (x, y), jangkauan maksimum x, sebaran lateral σᵧ, luas area yang memuat 90% massa, dan beban puncak (kg/m²).
- Tabel jumlah parcel serta rata-rata diameter per status.

**Grafik**

| Fungsi | Isi grafik |
|--------|-----------|
| `plot_3d(res)` | Lintasan droplet 3D, diwarnai menurut diameter awal |
| `plot_three_views(res)` | Tampak atas (x–y), samping (x–z), dan depan (y–z) |
| `plot_footprint(res)` | Peta beban rainout di tanah (kg/m²) |
| `plot_balance(res)` | Neraca massa (metode buku vs Monte Carlo) dan sebaran rainout terhadap jarak |
| `plot_sensitivity(...)` | Peta sensitivitas luas jejak rainout dan jangkauan terhadap ψ dan kecepatan angin |

> **Catatan:** Notebook di repository ini disimpan tanpa output. Jalankan seluruh sel untuk menghasilkan angka dan grafik. Anda dapat menambahkan tangkapan layar hasil ke folder `images/` lalu menautkannya di bagian ini.

## 9. Validasi

**Bagian 6** memverifikasi implementasi terhadap contoh hitung pada buku acuan:

| Contoh | Besaran | Nilai buku | Toleransi pada `assert` |
|--------|---------|:----------:|:-----------------------:|
| 6-5 | Fraksi flash φ | 0,20 | ± 0,01 |
| 6-5 | Massa awan | ≈ 8000 kg | ± 200 kg |
| 6-4 | Fluks massa W | 6743 kg/m²·s | ± 20 |
| 6-4 | Laju alir | 3,3 kg/s | ± 0,1 |

Bila salah satu `assert` gagal, ada perubahan pada fungsi model buku yang perlu diperiksa.

## 10. Contoh penggunaan

Konfigurasi default pada **Bagian 7**:

```python
props = FluidProps()
scn = Scenario(
    T1=125.0,                  # suhu penyimpanan (K)
    d_hole=0.025,              # diameter lubang (m)
    z0=1.0,                    # tinggi lubang (m)
    theta_deg=0.0,             # semburan horizontal
    psi_deg=30.0,              # 30° terhadap arah angin
    spray_half_angle_deg=10.0,
    inventory=10000.0,         # massa dilepas (kg)
    u_ref=3.0,                 # angin 3 m/s pada 10 m
    d_mmd=500e-6,              # MMD droplet 500 µm
    sigma_g=2.0,
    n_parcel=3000,
)

res = run_case(props, scn)

plot_3d(res)
plot_three_views(res)
plot_footprint(res)
plot_balance(res)
```

Contoh variasi:

```python
# Semburan ke atas 20° dan tegak lurus angin
scn2 = Scenario(theta_deg=20.0, psi_deg=90.0)

# Droplet lebih halus (rainout cenderung berkurang)
scn3 = Scenario(d_mmd=200e-6)

# Laju alir model Fletcher, pipa 200 mm
scn4 = Scenario(flow_model="fletcher", L_pipe_mm=200.0)

# Salin skenario dengan satu parameter diubah
from dataclasses import replace
scn5 = replace(scn, u_ref=8.0)
```

Sensitivitas azimut dan kecepatan angin:

```python
plot_sensitivity(props, scn,
                 psi_list=np.linspace(0, 180, 7),
                 u_list=[1.5, 3, 5, 8, 12],
                 n_parcel=800)
```

> **Tips:** Hasil Monte Carlo mengandung noise statistik. Naikkan `n_parcel` (misalnya 10.000) untuk hasil yang lebih halus, dan periksa kekonvergenan hasil. Pada analisis sensitivitas, `n_parcel` sengaja dikecilkan agar proses lebih cepat.

## 11. Batasan model

- Persamaan (6.7) memakai **Cp tetap**. Untuk LNG multikomponen, gunakan data termodinamika (misalnya CoolProp atau HYSYS).
- **Diameter droplet (`d_mmd`) dan sudut kerucut semprotan** adalah asumsi yang paling mempengaruhi hasil. Gunakan korelasi atau data eksperimen yang sesuai dengan kondisi Anda.
- Medan gas semburan memakai **peluruhan jet empiris**, bukan entrainment penuh atau CFD. Angin diasumsikan searah +x, tanpa halangan atau bangunan.
- **Belum dimodelkan:** gas dingin yang lebih berat dari udara, pendinginan tanah, serta pembentukan, penyebaran, dan penguapan *pool* (Tabel 6-8/6-9). Peta beban rainout dapat dipakai sebagai masukan awal untuk model pool.
- Hasil memiliki noise statistik Monte Carlo.
- **Ini estimasi awal.** Hasil harus diverifikasi sebelum dipakai untuk pengambilan keputusan keselamatan.

## 12. Referensi

- Cameron, Ian T. and Raman, Raghu. *Process Systems Risk Management*, Vol. 6.
- NIST Chemistry WebBook: Antoine Constants for Methane Vapor Pressure.
- Raza, Syed Shoaib. Avalia, Ruben. Cervantes, Jaime. 2001. *A 3-D Lagrangian (Monte Carlo) Method for Direct Plume Gamma Dose Rate Calculations*. Journal of Nuclear Science and Technology, 38:4, 254-260, DOI: 10.1080/18811248.2001.9715027
- Schiller, L. dan Naumann, A. (1935): *Drag Correlation for Spherical Particles*.


---

## Lisensi dan kontribusi

README ini mendokumentasikan implementasi notebook saat ini dan asumsi yang dicantumkan. Output model hanyalah perkiraan dan sebaiknya dicek secara mandiri sebelum digunakan secara teknis. Nilai properti kimia dan referensi bahaya bisa diubah oleh organisasi sumbernya; periksa catatan utama yang terbaru sebelum digunakan.
