# Skrining Risiko Hipertensi Usia Produktif di Kota Kendari

Skrining risiko hipertensi usia produktif memakai HistGradientBoosting dan
Linear Discriminant Analysis (LDA), dengan rekomendasi forward chaining dan
certainty factor.

Proyek Final Kecerdasan Buatan (EEA63032), Universitas Halu Oleo
Penulis: Nindi Dwiani (E1E125092)
Dosen: Rizal Adi Saputra, S.T., M.Kom.

## Masalah
Hipertensi sering tidak bergejala. Di Kota Kendari, estimasi penderita usia
15 tahun ke atas sekitar 76 ribu orang pada 2025, sedangkan pelayanan belum
menjangkau semuanya. Sistem ini membantu skrining awal sebelum tekanan darah
diukur.

## Komponen sistem
1. Analisis masalah: hipertensi usia produktif di Kota Kendari.
2. Model machine learning: HistGradientBoosting dan LDA, dibandingkan dengan
   pembagian data latih/uji 80:20, validasi silang 5 lipatan, confusion
   matrix, presisi, recall, dan F1.
3. Komponen AI klasik: forward chaining dengan 15 aturan IF-THEN dan
   certainty factor. Probabilitas model menjadi salah satu fakta (aturan R10).
4. Etika dan keberlanjutan: analisis bias, privasi data, risiko salah
   prediksi, rencana mitigasi, dan kaitan dengan SDGs tujuan 3.
5. Aplikasi: antarmuka Gradio yang dapat dicoba langsung.

## Data
- Kaggle, Hypertension-risk-model-main (lisensi MIT):
  https://www.kaggle.com/datasets/khan1803115/hypertension-risk-model-main
  (4.240 baris, dibatasi menjadi 4.073 baris usia produktif, 9 fitur tanpa
  tekanan darah)
- Statistik Dinas Kesehatan Provinsi Sulawesi Tenggara 2023-2025 (angka
  agregat per wilayah dan jenis kelamin)

Tidak ada data pribadi yang dipakai. Seluruh data tanpa identitas.

## Cara menjalankan
1. Buka file notebook (.ipynb) di Google Colab.
2. Pilih Runtime, lalu Run all.
3. Aplikasi Gradio muncul pada sel terakhir dan menghasilkan tautan publik
   sementara.

## Hasil utama (data uji, n = 815)
| Model | Akurasi | Presisi | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| HistGradientBoosting | 0,682 | 0,480 | 0,734 | 0,580 | 0,765 |
| LDA (model final) | 0,707 | 0,507 | 0,701 | 0,589 | 0,760 |

Porsi kasus berisiko pada sistem hibrida: 15,5% (rendah), 38,7% (sedang),
54,2% (tinggi).

## Keterbatasan
Data latih berasal dari luar Indonesia dengan usia 32-64 tahun. Recall pada
usia 39 tahun ke bawah rendah (0,182). Nilai CF belum divalidasi pakar.
Hasil adalah skrining awal, bukan diagnosis.

## Pernyataan penggunaan AI
- Alat: Claude (Anthropic).
- Bagian yang dibantu: penyusunan struktur dan perapian bahasa draft paper,
  dan, pencarian dan penyusunan daftar rujukan . Kode
  notebook saya tulis sendiri.
- Cara memeriksa: semua angka dicocokkan dengan keluaran notebook, rujukan
  diperiksa lewat DOI, dan saya dapat menjelaskan serta mengubah kode sendiri.
