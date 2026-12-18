# Echo-Generator-Echo-Cancellation-Z-Transform
Pemodelan dan penghapusan gema audio multi-pantulan (4 pantulan, delay 90–360 ms) berbasis Transformasi-Z (filter FIR &amp; invers IIR) dengan identifikasi kanal Two-Stage Sparse NLMS di Python. Dilengkapi pra-pemrosesan WAV, stabilisasi BIBO, evaluasi SNR/RMSE/korelasi Pearson, dan visualisasi diagnostik.


# Pemodelan & Penghapusan Gema Audio Menggunakan Transformasi-Z

Repositori ini berisi implementasi pengolahan sinyal digital (DSP) untuk memodelkan kanal gema multi-pantulan jarak lebar, mengidentifikasi respons impuls kanal secara adaptif dengan **Two-Stage Sparse NLMS**, dan menghapus gema menggunakan filter invers **IIR pada domain-Z**. Proyek ini dibangun sebagai tugas terstruktur mata kuliah Pengolahan Sinyal Digital (S1 Sains Data, Universitas Negeri Surabaya).

## Daftar Isi
- [Fitur Utama](#fitur-utama)
- [Model Matematis Domain-Z](#model-matematis-domain-z)
- [Keperluan Teknis](#keperluan-teknis)
- [Struktur Direktori](#struktur-direktori)
- [Cara Setup & Instalasi](#cara-setup--instalasi)
- [Cara Penggunaan](#cara-penggunaan)
- [Arsitektur Fungsi Inti](#arsitektur-fungsi-inti)
- [Hasil Eksperimen](#hasil-eksperimen)
- [Anggota Kelompok](#anggota-kelompok)

---

## Fitur Utama
- **Pembangkitan Gema Multi-Pantulan (FIR):** Mensimulasikan 4 pantulan gema berjarak lebar (90–360 ms) dengan penguatan yang terjamin stabil secara BIBO (*Bounded-Input Bounded-Output*) dan memiliki *headroom* anti-*clipping*.
- **Pra-pemrosesan Dataset Otomatis:** Ekstraksi otomatis arsip `.zip` berisi file `.wav`, konversi ke *mono* 16 kHz, penyeragaman durasi (6,125 detik / 98.000 sampel), normalisasi puncak (*peak normalization*), serta ekspor ke `.wav` dan `.npz`.
- **Identifikasi Kanal Adaptif (Two-Stage Sparse NLMS):**
  - *Tahap 1 (Eksplorasi):* Memindai seluruh panjang filter untuk menemukan kandidat lokasi *delay* pantulan.
  - *Tahap 2 (Pemurnian Sparse):* Mengoptimalkan bobot hanya pada *tap* aktif (beserta margin `±2` sampel) agar konvergensi cepat dan presisi tinggi.
- **Stabilisasi Filter Invers & Penghapusan Gema (IIR):** Memangkas *noise tap* non-aktif, membatasi jumlah gain pantulan ($\sum \vert{}g_k\vert{} < 1$) untuk menjaga stabilitas filter invers, lalu merekonstruksi sinyal bersih melalui `scipy.signal.lfilter`.
- **Evaluasi & Diagnostik:** Pengukuran **SNR (dB)**, **RMSE**, dan **korelasi Pearson** pada *test set* independen, ditambah visualisasi diagnostik 5 panel (1500 × 1200 piksel) dan pemutar audio interaktif.

---

## Model Matematis Domain-Z

### 1. Sistem Pembangkit Gema (`F_Echo_Generator` — Filter FIR)
Sistem memodelkan gema ruang lebar dengan **4 pantulan** pada jarak dasar $N = 90\text{ ms}$ ($1440$ sampel pada $f_s = 16000\text{ Hz}$), sehingga ekor pantulan membentang hingga $360\text{ ms}$ ($5760$ sampel):

$$y[n] = x[n] + 0.48\,x[n - N] + 0.24\,x[n - 2N] + 0.12\,x[n - 3N] + 0.06\,x[n - 4N]$$

$$H(z) = \frac{Y(z)}{X(z)} = 1 + 0.48\,z^{-N} + 0.24\,z^{-2N} + 0.12\,z^{-3N} + 0.06\,z^{-4N}$$

Total penguatan pantulan (norma $L_1$ di luar *tap* utama):

$$\sum_{k=1}^{4} \vert{}g_k\vert{} = 0.48 + 0.24 + 0.12 + 0.06 = 0.90 < 1.0$$

Karena jumlah absolut koefisien pantulan kurang dari $1.0$, seluruh *pole* dari sistem inversnya dijamin berada di dalam lingkaran satuan (*unit circle*), sehingga filter invers bersifat **stabil BIBO**. Selain itu, normalisasi puncak sinyal bersih disetel pada `0.48` agar amplitudo puncak pasca-gema tetap aman dari *clipping* ($0.48 \times 1.90 = 0.912 \le 1.0$).

### 2. Sistem Penghapus Gema (`F_Echo_Canceller` — Filter Invers IIR)
Berdasarkan respons impuls estimasi $\hat{h}[n]$ yang telah distabilkan:

$$H_{\text{inv}}(z) = \frac{1}{\hat{H}(z)} = \frac{1}{1 + \sum_{k=1}^{M} \hat{g}_k\,z^{-k}}$$

$$\hat{x}[n] = y[n] - \sum_{k=1}^{M} \hat{g}_k\,\hat{x}[n - k]$$

---

## Keperluan Teknis

### Lingkungan Eksekusi
- **Google Colab** (direkomendasikan agar siap pakai tanpa instalasi *backend* audio tambahan) atau **Python 3.x** secara lokal dengan Jupyter Notebook / JupyterLab / VS Code.
- **Perangkat Keras:** Cukup dijalankan di CPU standar (tanpa GPU) karena seluruh komputasi menggunakan NumPy/SciPy dengan dataset skala kecil (8 file berdurasi 6,125 detik).

### Pustaka Python (`requirements.txt`)
```text
numpy
pandas
matplotlib
librosa
scipy
ipython
```
*(Modul bawaan Python yang turut digunakan: `os`, `glob`, dan `zipfile`.)*

### Format Dataset Input
- Folder bernama `Audio Training/` yang berisi kumpulan file audio berformat `.wav`, **atau**
- Satu file arsip `.zip` di direktori kerja utama yang memuat folder `Audio Training/` (akan diekstrak otomatis pada Sel 3 jika folder belum tersedia).
- Pada eksperimen utama digunakan 8 file audio: `bagpipe.wav`, `ballad.wav`, `bartok.wav`, `beat.wav`, `beatles.wav`, `bigband.wav`, `birdland.wav`, dan `blues.wav`.

---

## Struktur Direktori

Setelah notebook dijalankan seluruhnya, struktur direktori akan terbentuk sebagai berikut:

```text
Pemodelan-Penghapusan-Gema-ZTransform/
├── Audio Training/                     # Folder input dataset audio (.wav)
├── dataset_referensi_clean/            # Output: audio bersih hasil normalisasi & trim/pad (16 kHz, 98.000 sampel)
├── dataset_hasil_gema_lebar/           # Output: audio bergema (*_echo_lebar.wav)
├── dataset_hasil_bebas_gema/           # Direktori output audio hasil pemulihan gema
├── dataset_echo_lebar_ztransform.npz   # Dataset numerik (X_clean, Y_echo, h_true, filenames, fs)
├── requirements.txt                    # Daftar dependensi Python (opsional untuk setup lokal)
├── notebook_tugas.ipynb                # Notebook utama eksperimen DSP
└── README.md
```

---

## Cara Setup & Instalasi

### Opsi A: Google Colab (Paling Praktis)
1. Buka [Google Colab](https://colab.research.google.com/) dan unggah file notebook `.ipynb` dari repositori ini.
2. Buka panel **Files** (ikon folder di bilah kiri), lalu unggah file `.zip` dataset audio (yang di dalamnya memuat folder `Audio Training/*.wav`) ke direktori utama Colab (`/content/`).
3. Pustaka inti (`numpy`, `pandas`, `matplotlib`, `librosa`, `scipy`, `IPython`) umumnya sudah tersedia di Colab. Jika muncul *error* modul belum terpasang, jalankan di sel baru:
   ```bash
   !pip install librosa scipy matplotlib pandas numpy
   ```
4. Jalankan sel secara berurutan dari **Bagian 1** hingga **Bagian 5**.

### Opsi B: Lingkungan Lokal (Jupyter Notebook / VS Code)
1. *Clone* repositori ini lalu masuk ke foldernya:
   ```bash
   git clone [https://github.com/USERNAME/Pemodelan-Penghapusan-Gema-ZTransform.git](https://github.com/USERNAME/Pemodelan-Penghapusan-Gema-ZTransform.git)
   cd Pemodelan-Penghapusan-Gema-ZTransform
   ```
2. *(Opsional namun disarankan)* Buat dan aktifkan *virtual environment*:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Linux / macOS:
   source .venv/bin/activate
   ```
3. Pasang seluruh dependensi:
   ```bash
   pip install -r requirements.txt
   # atau langsung:
   pip install numpy pandas matplotlib librosa scipy ipython jupyter
   ```
4. Pastikan folder `Audio Training/` berisi file `.wav` berada di satu direktori dengan notebook (atau taruh arsip `.zip`-nya di direktori yang sama).
5. Buka notebook melalui `jupyter notebook` atau ekstensi Jupyter di VS Code, lalu jalankan sel secara berurutan.

---

## Cara Penggunaan

Jalankan sel-sel pada notebook secara berurutan:

1. **Bagian 1 — Konfigurasi Ruang Gema Lebar & Struktur Direktori**
   Menginisialisasi frekuensi sampling, durasi sampel, parameter pantulan (`ECHO_DELAY_N_MS`, `ECHO_GAINS`, `PEAK_NORM_TARGET`), serta membuat direktori output otomatis.
2. **Bagian 2 — Arsitektur Inti DSP Domain-Z & Metrik Evaluasi**
   Mendefinisikan fungsi pembentuk respons impuls, generator gema FIR, stabilisasi impuls, filter invers penghapus gema IIR, dan perhitungan metrik evaluasi.
3. **Bagian 3 — Pemrosesan Dataset & Pembangkitan Audio Bergema Lebar**
   Mengekstrak arsip `.zip` (bila folder `Audio Training/` belum ada), menyeragamkan seluruh file `.wav` ke `(8, 98000)`, menyimpan file referensi bersih dan file bergema, lalu mengekspor array numerik ke `dataset_echo_lebar_ztransform.npz`.
4. **Bagian 4 — Identifikasi Kanal dengan Two-Stage Sparse NLMS**
   Membagi dataset menjadi **80% Train (6 file)** dan **20% Test (2 file)** dengan `seed=42`, lalu menjalankan NLMS dua tahap (`filter_len = len(h_true) + 100 = 5861` *tap*) untuk mengestimasi koefisien $\hat{h}[n]$.
5. **Bagian 5 — Pemilihan Sampel, Audit Metrik & Visualisasi Diagnostik**
   - Sebelum menjalankan sel evaluasi akhir, tentukan audio sampel yang ingin diperiksa dengan mengubah variabel `sample_idx` (default: `2` / `bartok.wav`), atau memilih langsung berdasarkan nama file:
     ```python
     # Opsi A: berdasarkan indeks (0 - 7)
     sample_idx = 2

     # Opsi B: berdasarkan nama file
     # sample_idx = int(np.where(files_ds == "bartok.wav")[0][0])
     ```
   - Jalankan sel evaluasi terakhir untuk melihat tabel performa *test set*, rata-rata peningkatan SNR & korelasi, grafik diagnostik 5 panel, dan pemutar audio hasil pemulihan.

### Kustomisasi Parameter Eksperimen
Seluruh parameter utama terpusat pada **Sel 1**:

| Parameter | Nilai Default | Keterangan |
| :--- | :--- | :--- |
| `TARGET_SR` | `16000` | Frekuensi sampling audio (Hz) |
| `TARGET_SAMPLES` | `98000` | Panjang seragam sinyal (6,125 detik) |
| `ECHO_DELAY_N_MS` | `90.0` | Jarak dasar antar pantulan $N$ (ms) |
| `ECHO_GAINS` | `(0.48, 0.24, 0.12, 0.06)` | Koefisien penguatan 4 pantulan ($\sum |g_k| < 1.0$) |
| `PEAK_NORM_TARGET` | `0.48` | Target normalisasi puncak sinyal bersih (anti-*clipping*) |
| `explore_epochs` / `refine_epochs` | `12` / `15` | Batas maksimum *epoch* Tahap 1 dan Tahap 2 NLMS |
| `sparse_thresh` / `max_l1_sum` | `0.03` / `0.95` | Ambang pemangkasan *noise tap* dan batas stabilitas BIBO |

---

## Arsitektur Fungsi Inti

| Fungsi | Lokasi | Peran |
| :--- | :--- | :--- |
| `build_echo_impulse_response(...)` | Sel 2 | Membentuk vektor respons impuls $h[n]$ untuk filter FIR $H(z)$ |
| `F_Echo_Generator(...)` | Sel 2 | Menghasilkan sinyal bergema $y[n] = x[n] * h[n]$ via `signal.lfilter` |
| `stabilize_impulse_response(...)` | Sel 2 | Normalisasi terhadap $h[0]$, pemangkasan *tap* kecil (`< 0.03`), dan pembatasan norma $L_1$ (`< 0.95`) |
| `F_Echo_Canceller(...)` | Sel 2 | Memulihkan sinyal melalui sistem invers IIR $\hat{X}(z) = Y(z)/\hat{H}(z)$ |
| `evaluate_signal_metrics(...)` | Sel 2 | Menghitung SNR (dB), RMSE, dan korelasi Pearson terhadap sinyal referensi bersih |
| `identify_echo_nlms_two_stage(...)` | Sel 4 | Estimasi respons impuls kanal gema dengan *Two-Stage Sparse NLMS* |

---

## Hasil Eksperimen

### 1. Identifikasi Kanal (Two-Stage Sparse NLMS)
- **Pembagian Data:** 6 file *Train Set* | 2 file *Test Set* (`seed=42`)
- **Tahap 1 (Eksplorasi, `mu=1.0`, stride 2):** Mendeteksi 12 kandidat *tap* (epoch 4), 11 *tap* (epoch 8), dan mengerucut menjadi 5 *tap* (epoch 12). Mengunci **23 tap aktif** beserta margin sekitarnya untuk pemurnian.
- **Tahap 2 (Pemurnian Sparse, `mu=0.5`, full stride):** Perubahan relatif bobot turun dari `0.045306` (epoch 1) menjadi `0.000000` (epoch 2), sehingga konvergensi tercapai pada **epoch ke-2** (`delta_w < 1e-6`).
- **Galat Relatif Koefisien $\hat{h}[n]$:** **`0.0000%`**

| Komponen $z^{-k}$ | Waktu Tunda ($t$) | Koefisien Teridentifikasi | Target Sejati |
| :--- | :---: | :---: | :---: |
| $z^{-0}$ | 0.0 ms | `1.0000` | `1.0000` |
| $z^{-1440}$ | 90.0 ms | `0.4800` | `0.4800` |
| $z^{-2880}$ | 180.0 ms | `0.2400` | `0.2400` |
| $z^{-4320}$ | 270.0 ms | `0.1200` | `0.1200` |
| $z^{-5760}$ | 360.0 ms | `0.0600` | `0.0600` |

### 2. Performa Pemulihan Sinyal (*Test Set* Independen)

| Nama File | Split | SNR Bergema (dB) | SNR Pulih (dB) | Peningkatan SNR (dB) | RMSE Bergema | RMSE Pulih | Korelasi Bergema | Korelasi Pulih |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `bagpipe.wav` | TEST | 5.35 | 146.97 | +141.62 | 0.03851 | 0.0 | 0.8803 | 1.0 |
| `bigband.wav` | TEST | 5.75 | 146.95 | +141.19 | 0.03665 | 0.0 | 0.8819 | 1.0 |

**Rata-rata Performa *Test Set*:**
- Rata-rata SNR Bergema: **`5.55 dB`**
- Rata-rata SNR Pulih: **`146.96 dB`**
- Rata-rata Peningkatan SNR: **`+141.41 dB`**
- Rata-rata Korelasi Pulih: **`1.0000`** *(naik dari `0.8811`)*

> **Catatan Evaluasi:** Nilai SNR ~146,96 dB dan RMSE `0.0` pada tampilan pembulatan dicapai karena kanal gema dimodelkan secara sintetis (deterministik tanpa *noise* lingkungan tambahan) sehingga galat pemodelan invers berada pada kisaran presisi aritmetika *floating-point* `float64` (konstanta proteksi logaritma `1e-12`). Pada skenario rekaman akustik dunia nyata yang mengandung *noise* latar dan pantulan kontinu (*reverberation*), performa invers akan dibatasi oleh SNR rekaman dan ketepatan estimasi impuls.

---

## Anggota Kelompok
1. **Fakhri Naufal Rizq** — NIM: `25031554202` *(S1 Sains Data, Universitas Negeri Surabaya)*
2. **Akhmad Ramadhani** — NIM: `25031554232`
3. **Muhammad Hadi Lesmana** — NIM: `25031554271`
