# Pengaruh Penggunaan AI terhadap Produktivitas

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DzaKidz/AI-Usage-Productivity-Regression/blob/main/notebooks/regresi_linear_ai_produktivitas.ipynb)

Analisis regresi linear dengan pendekatan CRISP-DM untuk melihat apakah cara seseorang memakai AI berhubungan dengan skor produktivitasnya. Proyek ini adalah tugas akhir (UAS) mata kuliah Fundamental Data Analyst.

## Hasil utama

Model regresi linear menjelaskan sekitar **58%** variasi skor produktivitas pada data uji, dan lebih akurat daripada baseline yang selalu menebak rata-rata.

| Metrik | Regresi linear | Baseline (rata-rata) |
| --- | --- | --- |
| MSE | 1,0360 | 2,4810 |
| RMSE | 1,0179 | 1,5751 |
| R² | 0,5824 | 0,0000 |
| MAPE | 15,74% | 26,96% |

Validasi silang 5-fold memberi R² rata-rata **0,54** (simpangan baku 0,06), jadi angka 0,58 dari satu pembagian data uji sedikit di atas rata-rata.

Temuan:

- **Jam pakai AI per hari** paling berhubungan dengan produktivitas (korelasi 0,78, koefisien 0,4418). Dengan fitur lain tetap, setiap tambahan 1 jam per hari berhubungan dengan skor sekitar 0,44 poin lebih tinggi.
- **Waktu yang dihemat per minggu** juga berhubungan positif (korelasi 0,76, koefisien 0,1450).
- **Biaya langganan AI** hampir tidak berhubungan dengan produktivitas (korelasi 0,01, koefisien 0,0027).

![Jam pakai AI vs produktivitas](images/jam_pakai_ai_vs_produktivitas.png)

## Isi repo

```
.
├── notebooks/regresi_linear_ai_produktivitas.ipynb   program lengkap (Google Colab)
├── data/AI_Usage_and_Impact_on_Students_and_Professionals.csv
├── images/                                           grafik hasil program
├── slides/                                           slide presentasi (.pptx)
└── requirements.txt
```

## Alur kerja (CRISP-DM)

1. **Business Understanding:** menentukan pertanyaan dan tujuan analisis.
2. **Data Understanding:** memeriksa struktur data (300 baris, 19 kolom), data kosong, dan duplikat.
3. **Data Preparation:** menghapus 12 baris duplikat dan 4 kolom yang tidak dipakai, mengubah teks seperti "2 hrs" menjadi angka, menghapus baris tanpa target dan nilai tidak wajar (tersisa 270 baris), one-hot encoding (7 fitur menjadi 14 kolom), pembagian data 80:20 (216 latih, 54 uji), dan pengisian data kosong dengan median data latih.
4. **Modeling:** `LinearRegression` dari scikit-learn, dibandingkan dengan baseline rata-rata.
5. **Evaluation:** MSE, RMSE, R², MAPE, validasi silang 5-fold, dan grafik aktual vs prediksi.

![Heatmap korelasi](images/heatmap_korelasi.png)

## Cara menjalankan

**Google Colab**

1. Klik tombol **Open in Colab** di atas.
2. Pilih **Runtime > Run all**. Data dibaca langsung dari repo ini, jadi tidak perlu upload file.

**Komputer sendiri**

```bash
pip install -r requirements.txt
```

Lalu buka notebook dari folder `notebooks/` dan jalankan semua sel. Notebook otomatis membaca CSV dari folder `data/`, atau langsung dari repo GitHub kalau folder itu tidak ada (misalnya di Colab).

## Keterbatasan

- Datanya kecil: 270 baris setelah dibersihkan, dengan 54 data uji.
- Skor produktivitas adalah penilaian diri responden, bukan pengukuran objektif.
- Hasilnya menunjukkan hubungan, bukan sebab-akibat.
- Jam pakai AI dan waktu yang dihemat berkorelasi 0,90, sehingga koefisien keduanya tidak stabil dan tidak bisa dibaca sendiri-sendiri.
- Sumber data tidak menjelaskan cara pengumpulannya, jadi temuan ini belum bisa digeneralisasi ke dunia nyata.

## Dataset

[AI Usage and Impact on Students & Professionals](https://www.kaggle.com/datasets/eishatuzzuhra/ai-usage-and-impact-on-students-and-professionals) oleh Eisha Tuz Zuhra di Kaggle, versi 4 (diperbarui 13 November 2026). Lisensi: CC0: Public Domain, jadi data boleh dipakai dan dibagikan ulang tanpa izin.

## Penulis

Ahmad Dzaky Muklas Saputra (19251240)
