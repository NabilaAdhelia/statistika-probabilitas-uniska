# Milestone 1: EDA Students Performance in Exams

## Deskripsi Dataset
Dataset berisi 1000 siswa dengan 8 kolom: gender, race/ethnicity,
parental level of education, lunch, test preparation course, serta
skor math, reading, dan writing.

Sumber: Kaggle, "Students Performance in Exams" (Jakki Seshapanpu).
Link: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

## Cara Menjalankan
1. Buka notebook di Google Colab.
2. Upload file StudentsPerformance.csv ke sesi Colab.
3. Jalankan semua sel (Runtime > Run all).

## Ringkasan Insight
- Data bersih (tanpa missing value dan duplikat), distribusi skor
  simetris, outlier hanya di sisi bawah.
- Siswa yang menyelesaikan test prep memiliki skor lebih tinggi di
  semua mata ujian (writing 74,42 vs 64,50).
- Siswa dengan lunch standard memiliki skor lebih tinggi, selisih
  terbesar di math (70,03 vs 58,92).
- Perempuan unggul di reading dan writing, laki-laki unggul di math.
- Korelasi reading-writing sangat kuat (0,955).
- Rata-rata skor naik seiring tingkat pendidikan orang tua
  (63,10 hingga 73,60).

## Hipotesis Milestone 2
- H1 (t-test): skor writing berbeda antara test_prep completed vs none.
- H2 (t-test): skor math berbeda antara lunch standard vs free/reduced.
- H3 (ANOVA): avg_score berbeda antar tingkat pendidikan orang tua.

## Screenshot
![Dashboard](dashboard.png)
![Heatmap](heatmap.png)
![Scatter](scatter.png)
![Boxplot per kelompok](boxplot_kelompok.png)

## Struktur Repo
- `Milestone1_EDA_StudentsPerformance.ipynb`: analisis EDA lengkap
- `StudentsPerformance.csv`: dataset
- `dashboard.png`, `heatmap.png`, `scatter.png`, `boxplot_kelompok.png`: hasil visualisasi

## Milestone 3: Sampling Distribution & Confidence Interval

**Dataset:** Students Performance (1.000 siswa)  

**Metrik utama:** skor writing | **Grup:** test preparation course (completed vs none)

### Ringkasan Hasil
- **Sampling distribution:** SE empiris mendekati SE teori (σ/√n) untuk n = 30, 100, 300 (mis. n = 300: 0,864 vs 0,877).
- **CI 95% rata-rata writing (semua siswa):** rumus [67,11; 69,00] vs bootstrap [67,10; 69,01]. Hampir identik.
- **CI 95% selisih (completed - none):** 9,91 poin. Rumus Welch [8,10; 11,72], bootstrap [8,13; 11,69]. Tidak memuat 0. Cohen's d = 0,69.
- **Power analysis (MDE 3 poin):** power = 88%, MDE terkecil terdeteksi (power 80%) = 2,67 poin. Data cukup.
- **Rekomendasi:** SHIP. Dorong siswa mengikuti test prep.
- **Catatan risiko:** data observasional (bukan bukti kausal), faktor pengganggu belum dikendalikan, analisis baru pada skor writing.

**Notebook:** [Milestone3_Sampling_CI_StudentsPerformance.ipynb](https://github.com/NabilaAdhelia/statistika-probabilitas-uniska/blob/main/Milestone3_Sampling_CI_StudentsPerformance.ipynb)

## Milestone 4: Uji Hipotesis Satu Sampel

**Dataset:** Students Performance (1.000 siswa)

**Pertanyaan bisnis:** apakah kinerja siswa dan jangkauan program test preparation sudah memenuhi target sekolah? Arah uji ditetapkan sebelum uji dijalankan, berdasarkan pertanyaan keputusan, bukan berdasarkan data. Taraf signifikansi α = 0,05.

### Rencana Uji
| Uji | Kolom | Acuan | Sumber acuan | H₁ (arah) |
|---|---|---|---|---|
| Mean (t-test) | math | μ₀ = 70 | KKM 70 (patokan umum sekolah) | μ < 70 (one-sided) |
| Proporsi (z-test) | test_prep = completed | p₀ = 0,40 | Target jangkauan program (asumsi) | p < 0,40 (one-sided) |
| Median (sign test) | writing | median₀ = 70 | Titik "cukup baik", sama dengan KKM | median ≠ 70 (two-sided) |

### Ringkasan Hasil
- **Mean math vs 70:** rata-rata 66,09 (selisih −3,91 poin), t(999) = −8,16, p = 5,15×10⁻¹⁶, CI 95% [65,15; 67,03], Cohen's d = −0,26. H₀ ditolak. Wilcoxon memberi kesimpulan sama. Selisih melewati ambang praktis 3 poin, tetapi effect size kecil.
- **Proporsi test prep vs 40%:** p̂ = 35,8% (selisih −4,2 poin persentase), z = −2,71, p = 0,0034 (exact binomial p = 0,0035), CI Wilson 95% [32,9%; 38,8%], Cohen's h = −0,09. H₀ ditolak. Signifikan secara statistik tetapi selisih masih di bawah ambang praktis 5 poin persentase.
- **Median writing vs 70:** median 69,0 (selisih −1,0 poin). Sign test p = 0,0824 (456 dari 967 siswa di atas 70), CI bootstrap median [68,0; 70,0]. Gagal tolak H₀. Wilcoxon memberi p = 0,0012, tetapi mengasumsikan distribusi simetris sedangkan writing miring ke kiri, sehingga sign test dipakai sebagai kesimpulan utama.
- **Arah uji:** simulasi menunjukkan memilih arah setelah melihat data menaikkan false positive dari sekitar 5% menjadi sekitar 10%.
- **Kesimpulan praktis:** math adalah satu-satunya area yang signifikan sekaligus melewati ambang praktis (efek kecil). Jangkauan test prep sedikit di bawah target, tidak mendesak. Writing sesuai acuan.
- **Keterbatasan:** nilai acuan adalah patokan asumsi, data observasional dari satu sumber publik, dan uji satu sampel tidak menjelaskan penyebab.

**Notebook:** [Milestone4_OneSample_StudentsPerformance_NabilaAdhelia.ipynb](https://github.com/NabilaAdhelia/statistika-probabilitas-uniska/blob/main/Milestone4_OneSample_StudentsPerformance_NabilaAdhelia.ipynb)

## Milestone 5: Uji Dua Sampel & Chi-Square

**Dataset:** Students Performance (1.000 siswa)

**Pertanyaan bisnis:** apakah ada kesenjangan kinerja antar kelompok siswa, dan faktor apa yang berkaitan dengannya? Semua uji dua sisi, α = 0,05, dengan koreksi Holm untuk 5 uji utama.

### Ringkasan Hasil
| Uji | Hasil | Efek | Bermakna praktis? |
|---|---|---|---|
| math ~ lunch (Welch t) | standard 70,03 vs free/reduced 58,92; selisih 11,11 poin, CI [9,21; 13,01], p = 5,54×10⁻²⁸ | d = 0,78 | Ya |
| reading ~ gender (Welch t) | perempuan 72,61 vs laki-laki 65,47; selisih 7,14 poin, CI [5,38; 8,89], p = 4,38×10⁻¹⁵ | d = 0,50 | Ya |
| Lulus math (≥ 70) ~ lunch (z dua proporsi) | 49,9% vs 24,5%; selisih 25,4 pp, CI [19,3; 31,1], p = 5,11×10⁻¹⁵ | RR = 2,04; OR = 3,07; h = 0,53 | Ya |
| parent_edu × lunch (χ²) | χ²(5) = 1,11, p = 0,953; tidak ada sel residual > 1,96 | V = 0,033 | Tidak |
| reading vs writing (paired t) | selisih 1,11 poin, CI [0,83; 1,40], p = 1,71×10⁻¹⁴ | d_z = 0,25 | Tidak |

- **Asumsi dan uji cadangan:** Levene, Shapiro, QQ-plot, expected count. Mann-Whitney, Fisher exact, dan Wilcoxon memberi kesimpulan yang sama dengan uji utama.
- **Desain berpasangan:** uji independen yang salah memberi p = 0,094, sedangkan paired t memberi p = 1,71×10⁻¹⁴ (SE 4,7× lebih kecil karena r = 0,955).
- **Koreksi Holm:** empat uji tetap signifikan, chi-square tetap tidak signifikan.
- **Confounder:** selisih math antar lunch bertahan setelah stratifikasi menurut pendidikan orang tua (11,21), test prep (11,21), dan gender (11,00). Pendidikan orang tua tidak berhubungan dengan lunch, tetapi hasil tetap berupa asosiasi, bukan kausalitas.
- **Keterbatasan:** data observasional, hipotesis dari eksplorasi data yang sama, confounder tak terukur mungkin ada.

**Notebook:** [Milestone5_TwoSample_ChiSquare_StudentsPerformance_NabilaAdhelia.ipynb](https://github.com/NabilaAdhelia/statistika-probabilitas-uniska/blob/main/Milestone5_TwoSample_ChiSquare_StudentsPerformance_NabilaAdhelia.ipynb)

## Ringkasan Temuan Milestone 1–5

| Milestone | Topik | Temuan utama |
|---|---|---|
| 1 | EDA | Data bersih, distribusi simetris. Skor lebih tinggi pada siswa dengan test prep dan lunch standard. Reading–writing berkorelasi 0,955. |
| 3 | Sampling & CI | Test prep berkaitan dengan skor writing +9,91 poin (CI Welch [8,10; 11,72], d = 0,69). Power 88% untuk MDE 3 poin. Rekomendasi: SHIP. |
| 4 | Uji satu sampel | Math di bawah KKM 70 (66,09; p = 5,15×10⁻¹⁶); jangkauan test prep di bawah target 40% (35,8%) tetapi kecil secara praktis; median writing tidak berbeda dari 70 (sign test p = 0,0824). |
| 5 | Uji dua sampel & χ² | Kesenjangan math antar lunch paling besar (11,11 poin, d = 0,78) dan bertahan setelah stratifikasi; perempuan unggul di reading (7,14 poin); pendidikan orang tua tidak berhubungan dengan lunch. |

**Benang merah:** tipe lunch dan test prep konsisten berkaitan dengan skor yang lebih tinggi di berbagai analisis, tetapi semuanya bersifat asosiasi
