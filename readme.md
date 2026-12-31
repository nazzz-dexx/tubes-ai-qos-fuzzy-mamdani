# Analisis Kualitas Layanan (QoS) Jaringan Internet Menggunakan Metode Fuzzy Mamdani dan Sugeno

Repositori ini berisi kode program, dataset, bukti validasi manual, grafik visualisasi, dan laporan untuk **Tugas Besar Kecerdasan Buatan 2026/2027** (S1 Teknik Komputer, Telkom University).

## Anggota Tim
- **Diaul Nazriel Akbar** (`101032430030`) — Wi-Fi Kos (Nazriel)
- **Achdan Rafiq Al-Baihaqi** (`101032400052`) — Wi-Fi LAN Apartemen
- **Jhon Nicholas Filbert** (`101032430010`) — Wi-Fi Kos (Jhon)

## Tautan Penting
- **Google Colab:** [Tubes QoS Fuzzy Mamdani & Sugeno](https://colab.research.google.com/drive/1Mq7OHKoTzfPVyAmNLg_3H6WQ4opEcWaZ?usp=sharing)
- **Google Sheets (Dataset & Validasi Manual):** [Dataset QoS Jaringan tubes](https://docs.google.com/spreadsheets/d/1WeGHj-aC8xhR9NjxS4gHf2TvJz5Ckqt6QgVsnpUYwL4/edit) (tab `Master_105_TIPHON_Fuzzy`, `Validasi_Manual`, dan `Grid_Centroid_301`)

## Struktur Repositori
```text
tubes-ai-qos-fuzzy-mamdani/
├── Tubes_QoS_Fuzzy_Mamdani_Sugeno_v9_copy.ipynb          # Notebook utama (TIPHON, Mamdani, Sugeno & Evaluasi 3 Panel)
├── Dataset QoS Jaringan tubes.xlsx                       # Dataset 105 sampel + Validasi_Manual + Grid_Centroid_301
├── KELOMPOK 5 - LAPORAN TUBES KECERDASAN BUATAN.docx     # Laporan akhir Word (template IEEE 2 kolom + Lampiran)
├── KELOMPOK 5 - LAPORAN TUBES KECERDASAN BUATAN.pdf      # Laporan akhir PDF
├── requirements.txt                                      # Daftar pustaka Python
├── Grafik Tubes/                                         # Grafik visualisasi hasil eksperimen
├── Lampiran_Validasi_Manual/                             # Scan lembar perhitungan manual tulis tangan (SK1–SK4)
└── readme.md
```

## Ringkasan Metode
- **Input (Trapezoidal Membership Function — 3 variabel):**
  - *Latency* (0–1500 ms): `Cepat`, `Sedang`, `Lambat` (titik silang 150 ms & 300 ms)
  - *Jitter* (0–1000 ms): `Kecil`, `Sedang`, `Besar` (titik silang 75 ms & 125 ms)
  - *Packet Loss* (0–100%): `Rendah`, `Sedang`, `Tinggi` (titik silang 3% & 15%)
- **Basis Aturan:** 27 aturan *IF–THEN* penuh (operator `AND = min`).
- **Fuzzy Mamdani:** Implikasi `min`, agregasi `max`, defuzzifikasi *Centroid* diskrit pada grid `N = 301` titik (`1,00`–`4,00`, `Δu = 0,01`).
- **Fuzzy Sugeno (Orde-Nol):** Konsekuen konstanta *singleton* (`Buruk = 1,375`, `Sedang = 2,250`, `Bagus = 3,125`, `Sangat Bagus = 3,750`) dengan defuzzifikasi *Weighted Average*.
- **Pembanding:** Standar tegas (*crisp*) **ETSI TIPHON** (`ETSI TR 101 329 V2.1.1` & `ETSI TS 101 329-2 V1.1.1`).

## Ringkasan Hasil Utama (105 Sampel, 9 Server)

| Perbandingan Metode | Cocok / Total | Akurasi | Cohen's Kappa | Spearman | MAE | RMSE |
|---|---:|---:|---:|---:|---:|---:|
| **Fuzzy Mamdani vs TIPHON** | 99 / 105 | **94,29%** | **0,874** | **0,972** | 0,130 | 0,206 |
| **Fuzzy Sugeno vs TIPHON** | 100 / 105 | **95,24%** | **0,894** | **0,972** | 0,136 | 0,204 |
| **Konsistensi Mamdani vs Sugeno** | 104 / 105 | **99,05%** | **0,979** | **1,000** | 0,020 | 0,028 |

- **Distribusi kategori (Sangat Bagus / Bagus / Sedang / Buruk):**
  - TIPHON: `75 / 22 / 6 / 2`
  - Fuzzy Mamdani: `74 / 20 / 7 / 4`
  - Fuzzy Sugeno: `75 / 19 / 7 / 4`
- **Validasi 4 Studi Kasus Manual (*test oracle*, tab `Validasi_Manual`):**
  - **SK1 (Optimal — No 11 Achdan, Google):** Manual `3,732` | Mamdani `3,732` | Sugeno `3,750` (*Sangat Bagus*)
  - **SK2 (Transisi — No 81 Nazriel, Google):** Manual `2,630` | Mamdani `2,630` | Sugeno `2,693` (*Sedang*)
  - **SK3 (Batas Silang `μ = 0,5`):** Manual `2,814` | Mamdani `2,814` | Sugeno `2,766` (*Bagus*)
  - **SK4 (Ekstrem Buruk):** Manual `1,386` | Mamdani `1,386` | Sugeno `1,375` (*Buruk*)

## Cara Menjalankan
1. **Google Colab (direkomendasikan):** Buka tautan Colab di atas atau unggah `Tubes_QoS_Fuzzy_Mamdani_Sugeno_v9_copy.ipynb`, lalu pilih **Runtime → Run all**.
2. **Lokal (Python 3):**
   ```bash
   pip install -r requirements.txt
   jupyter notebook Tubes_QoS_Fuzzy_Mamdani_Sugeno_v9_copy.ipynb
   ```

## Referensi
1. ETSI. (1999). *ETSI TR 101 329 V2.1.1: TIPHON General Aspects of Quality of Service (QoS)*. [PDF](https://www.etsi.org/deliver/etsi_tr/101300_101399/101329/02.01.01_60/tr_101329v020101p.pdf)
2. ETSI. (2000). *ETSI TS 101 329-2 V1.1.1: TIPHON End to End Quality of Service in TIPHON Systems*. [PDF](https://www.etsi.org/deliver/etsi_ts/101300_101399/10132902/01.01.01_60/ts_10132902v010101p.pdf)
3. Mamdani, E. H., & Assilian, S. (1975). An Experiment in Linguistic Synthesis with a Fuzzy Logic Controller. *International Journal of Man-Machine Studies*, 7(1), 1–13. https://doi.org/10.1016/S0020-7373(75)80002-2
