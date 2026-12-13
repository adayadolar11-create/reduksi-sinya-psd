# Simulasi Reduksi PAPR dan Analisis BER pada Sistem OFDM (Proposed BSLM vs C-SLM)

Repositori ini berisi kode simulasi untuk mengevaluasi kinerja metode **Proposed Blind Selected Mapping (BSLM)** dibandingkan dengan **Conventional Selected Mapping (C-SLM)** dan **GreenOFDM** pada sistem *Orthogonal Frequency Division Multiplexing* (OFDM).

## Tahapan Simulasi

Notebook ini terbagi menjadi empat bagian utama:

1. **Simulasi PAPR & CCDF (*Complementary Cumulative Distribution Function*)**
   - Membandingkan performa reduksi *Peak-to-Average Power Ratio* (PAPR) antara Original OFDM, C-SLM ($U = 16, 25, 36, 49$), dan Proposed BSLM ($P = 4, 5, 6, 7$).
   - Menghasilkan kandidat sinyal melalui teknik penggabungan domain waktu ganjil-genap (*odd-even combination*) dari $P$ operasi IFFT dasar untuk membentuk $P^2$ kandidat.
2. **Visualisasi Sinyal Domain Frekuensi dan Domain Waktu**
   - Menampilkan perbandingan magnitudo subcarrier $|Z[k]|$ pada domain frekuensi serta penekanan daya puncak sesaat $|s[n]|^2$ pada domain waktu antara sinyal OFDM asli dan sinyal hasil reduksi BSLM.
3. **Analisis Kompleksitas Komputasi (CCRR)**
   - Menghitung rasio pengurangan kompleksitas komputasi (*Computational Complexity Reduction Ratio* / CCRR) untuk perkalian kompleks (*Complex Multiplication* / CM) dan penjumlahan kompleks (*Complex Addition* / CA) terhadap C-SLM dan GreenOFDM ($N = 64$).
4. **Simulasi *Bit Error Rate* (BER) Tanpa *Side Information***
   - Mengevaluasi performa deteksi *Blind Maximum Likelihood Estimation* (MLE) dibandingkan dengan penerima yang memiliki *Side Information* (SI) ideal pada kanal **AWGN** dan **Rayleigh Fading**.
   - Menganalisis rasio matriks pencampur singular ($\det = 0$) yang memengaruhi tingkat kesalahan deteksi *blind receiver*.

---

## Parameter Utama Simulasi

| Parameter | Nilai | Keterangan |
| :--- | :--- | :--- |
| **Skema Modulasi** | QPSK | Ternormalisasi ($1/\sqrt{2}$) |
| **Jumlah Subcarrier ($N$)** | `128` | `64` khusus untuk tabel validasi kompleksitas |
| **Jumlah Simbol PAPR** | `5000` | Digunakan untuk estimasi kurva CCDF |
| **Jumlah Simbol BER** | `800` | Dievaluasi pada berbagai level $E_s/N_0$ |
| **Random Seed** | `42` | Menggunakan `np.random.default_rng(42)` agar hasil reproduktif |

---

## Prasyarat & Instalasi

Pastikan Python 3.8+ sudah terpasang, lalu instal pustaka yang dibutuhkan:

```bash
pip install numpy pandas matplotlib jupyter
```

---

## Cara Menjalankan

1. Kloning repositori ini atau unduh file notebook (`.ipynb`):
   ```bash
   git clone <url-repositori-anda>
   cd <nama-folder-repositori>
   ```
2. Jalankan Jupyter Notebook atau buka langsung melalui VS Code / Google Colab:
   ```bash
   jupyter notebook
   ```
3. Jalankan seluruh sel kode secara berurutan dari atas ke bawah (*Run All*).

---
