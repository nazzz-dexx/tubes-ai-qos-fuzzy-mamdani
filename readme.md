# Analisis Kualitas Layanan (QoS) Jaringan Internet Menggunakan Metode Fuzzy Mamdani

Repositori ini berisi kode program, dataset, bukti validasi manual, grafik visualisasi, dan laporan untuk **Tugas Besar Kecerdasan Buatan 2026/2027** (S1 Teknik Komputer, Telkom University).

## Anggota Tim

* **Diaul Nazriel Akbar** (`101032430030`) — Wi-Fi Kos (Nazriel)

* **Muhammad Achdan Al-Baihaqi** (`101032400052`) — Wi-Fi LAN Apartemen

* **Jhon Nicholas Filbert** (`101032430010`) — Wi-Fi Kos (Jhon)

## Tautan Penting

* **Google Colab:** [Copy of Tubes_QoS_Fuzzy_Mamdani_v5.ipynb](https://colab.research.google.com/drive/1Mq7OHKoTzfPVyAmNLg_3H6WQ4opEcWaZ?usp=sharing)

* **Google Sheets (Dataset & Validasi Manual):** [Dataset QoS Jaringan tubes](https://docs.google.com/spreadsheets/d/1WeGHj-aC8xhR9NjxS4gHf2TvJz5Ckqt6QgVsnpUYwL4/edit) (tab `Master_105_TIPHON_Fuzzy`, `Validasi_Manual`, dan `Grid_Centroid_301`)

## Struktur Repositori

```
tubes-ai-qos-fuzzy-mamdani/
├── Copy_of_Tubes_QoS_Fuzzy_Mamdani_v5.ipynb   # Notebook utama Fuzzy Mamdani vs TIPHON
├── Dataset QoS Jaringan tubes.xlsx            # Dataset 105 sampel + Validasi_Manual + Grid_Centroid_301
├── Laporan_Tubes_AI_Fuzzy_Mamdani_Template_Asli.docx
├── requirements.txt                           # Daftar pustaka Python
├── Grafik Tubes/                              # 4 grafik visualisasi hasil eksperimen
└── README.md

```

## Ringkasan Metode

* **Input (Trapezoidal Membership Function):**

  * *Latency* (0–1500 ms): `Cepat`, `Sedang`, `Lambat` (titik silang 150 ms & 300 ms)

  * *Jitter* (0–1000 ms): `Kecil`, `Sedang`, `Besar` (titik silang 75 ms & 125 ms)

  * *Packet Loss* (0–100%): `Rendah`, `Sedang`, `Tinggi` (titik silang 3% & 15%)

* **Inferensi:** 27 aturan *IF–THEN* Mamdani (operator `MIN`, agregasi `MAX`).

* **Defuzzifikasi:** *Centroid* diskrit pada grid `N = 301` titik (`1,00`–`4,00`, `Δu = 0,01`).

* **Pembanding:** Standar tegas (*crisp*) **ETSI TIPHON** (`ETSI TR 101 329 V2.1.1` & `ETSI TS 101 329-2 V1.1.1`).

## Ringkasan Hasil Utama (105 Sampel, 9 Server)

* **Kesesuaian kategori Fuzzy Mamdani vs TIPHON:** **94,29%** (99/105 sampel)

* **Cohen's Kappa:** **0,874**

* **Korelasi Spearman:** **0,972**

* **Distribusi kategori:**

  * TIPHON: 75 Sangat Bagus / 22 Bagus / 6 Sedang / 2 Buruk

  * Fuzzy Mamdani: 74 Sangat Bagus / 20 Bagus / 7 Sedang / 4 Buruk

* **Validasi manual (test oracle, tab `Validasi_Manual`):**

  * SK1 (Optimal — No 11 Achdan, Google): `3,732` (selisih `< 0,001`)

  * SK2 (Transisi — No 81 Nazriel, Google): `2,630` (selisih `< 0,001`)

  * SK3 (Batas Silang `μ = 0,5`): `2,814` (selisih `< 0,001`)

  * SK4 (Ekstrem Buruk): `1,386` (selisih `< 0,001`)

## Cara Menjalankan

1. **Google Colab (direkomendasikan):** Buka tautan Colab di atas, lalu pilih **Runtime → Run all**.

2. **Lokal (Python 3):**

   ```
   pip install -r requirements.txt
   jupyter notebook Copy_of_Tubes_QoS_Fuzzy_Mamdani_v5.ipynb
   
   ```

## Referensi

1. ETSI. (1999). *ETSI TR 101 329 V2.1.1: TIPHON General Aspects of Quality of Service (QoS)*. [PDF](https://www.etsi.org/deliver/etsi_tr/101300_101399/101329/02.01.01_60/tr_101329v020101p.pdf)

2. ETSI. (2000). *ETSI TS 101 329-2 V1.1.1: TIPHON End to End Quality of Service in TIPHON Systems*. [PDF](https://www.etsi.org/deliver/etsi_ts/101300_101399/10132902/01.01.01_60/ts_10132902v010101p.pdf)

3. Mamdani, E. H., & Assilian, S. (1975). An Experiment in Linguistic Synthesis with a Fuzzy Logic Controller. *International Journal of Man-Machine Studies*, 7(1), 1–13. https://doi.org/10.1016/S0020-7373(75)80002-2