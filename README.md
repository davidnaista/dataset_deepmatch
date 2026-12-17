# DeepMatch Dataset

Dataset pendukung sistem **DeepMatch**, sistem evaluasi kelayakan judul skripsi berbasis *text mining* dengan *hybrid similarity* dan pembobotan adaptif, yang dikembangkan untuk Program Studi Sistem Informasi, Fakultas Sains dan Teknologi, UIN Raden Intan Lampung.

*English summary: supporting data for DeepMatch, a thesis-title similarity and feasibility checker for an Indonesian Information Systems study program. It contains 302 thesis titles (2025–2026), 2,138 anonymised title-check logs from the first public release (13 May–16 October 2026), the feasibility keyword lexicon, synonym and stopword lists, supervisor-expertise mappings, system parameters, and an anonymous summary of a 7-respondent pilot UAT. Text is in Indonesian; all files are UTF-8 CSV.*

## Isi

| File | Baris | Isi |
|---|---:|---|
| `data/skripsi_titles.csv` | 302 | Corpus judul skripsi angkatan 2025–2026 yang menjadi pembanding |
| `data/checking_history.csv` | 2.138 | Riwayat pengecekan judul pada rilis Increment 1 (13 Mei–16 Oktober 2026) |
| `data/checking_recommendations.csv` | 2.752 | Judul rekomendasi yang ditampilkan untuk setiap pengecekan di Increment 1 |
| `data/keywords.csv` | 593 | Keyword penilaian kelayakan per kategori indikator |
| `data/feasibility_indicators.csv` | 7 | Tujuh indikator kelayakan, poin maksimal, dan aturan penilaiannya (total 100 poin) |
| `data/synonyms.csv` | 38 | Kamus sinonim bawaan (varian → kata utama) untuk normalisasi teks |
| `data/stopwords.csv` | 60 | Stopword bahasa Indonesia dan Inggris yang dipakai `TextNormalizer` |
| `data/lecturers.csv` | 16 | Bidang keahlian dosen (ID pseudonim) dan kuota bimbingan |
| `data/expertise_terms.csv` | 184 | Pemetaan bidang keahlian → kata kunci judul, untuk saran dosen pembimbing |
| `data/topic_groups.csv` | 75 | Kelompok topik untuk infografis topik yang sering diangkat |
| `data/recommendation_categories.csv` | 7 | Kategori bank rekomendasi judul beserta kata pemicunya |
| `data/recommendation_titles.csv` | 29 | Bank judul rekomendasi awal per kategori |
| `data/students_by_cohort.csv` | 3 | Jumlah mahasiswa aktif per angkatan (agregat, 295 mahasiswa) |
| `data/parameters.csv` | 19 | Threshold, bobot dasar, parameter pembobotan adaptif, dan pre-filter |
| `data/uat_respondents_by_role.csv` | 3 | Jumlah responden pilot UAT per peran |
| `data/uat_scenario_summary.csv` | 25 | Rekap hasil dan kemudahan setiap skenario UAT |
| `data/uat_acceptance_summary.csv` | 12 | Rekap 12 pernyataan penerimaan sistem (skala 1–5) |
| `data/uat_open_answers.csv` | 33 | Jawaban terbuka UAT, tanpa identitas responden |

## Kamus data

### `skripsi_titles.csv`

| Kolom | Keterangan |
|---|---|
| `id` | ID judul pada database rilis Increment 1 |
| `tahun` | Tahun angkatan data judul (`2025` atau `2026`) |
| `judul` | Judul asli; spasi berlebih sudah dirapikan |
| `judul_normal` | Hasil `TextNormalizer` DeepMatch: huruf kecil, tanda baca dihapus, sinonim bawaan dinormalisasi, stopword dihapus, stemming Sastrawi 1.2.0 |
| `judul_hash` | SHA-256 dari `judul_normal`, dipakai untuk mendeteksi judul kembar |
| `duplikat_dari_id` | Bila terisi, judul ini kembar dengan judul ber-`id` tersebut (hash sama) |
| `author_id` | Pseudonim penulis (`A001`, …). Dipakai untuk mengenali beberapa judul dari penulis yang sama tanpa menampilkan nama |
| `tanggal_input` | Tanggal judul dimasukkan ke database (`2026-05-11` data awal, `2026-09-19` import angkatan) |

### `checking_history.csv`

| Kolom | Keterangan |
|---|---|
| `id` | ID pengecekan |
| `judul_input` | Judul yang dicek pengguna |
| `similarity_score` | Kemiripan tertinggi (%) menurut algoritma Increment 1 |
| `status` | `layak`, `revisi`, atau `ditolak` |
| `skor_kelayakan` | Skor kelayakan 0–100 menurut algoritma Increment 1 |
| `created_at` | Waktu pengecekan (waktu server) |

Skor pada file ini dihasilkan oleh **algoritma Increment 1**: bobot tetap 35/30/20/15, cosine tanpa IDF, tanpa stemming, dan pencocokan keyword sebagai substring. Data ini disertakan untuk analisis rilis awal, bukan sebagai label kebenaran. Contoh kelemahannya: keyword `ar` terdeteksi di dalam kata seperti "rantai", sehingga rata-rata skor kelayakan 87,2 turun menjadi 82,3 bila keyword dicocokkan sebagai kata utuh.

### File lain

- `keywords.csv`: `kategori`, `term`. Kategori `topik_ditolak` kosong secara bawaan.
- `feasibility_indicators.csv`: `indikator`, `poin_maks`, `dasar_penilaian` (`keyword` atau `jumlah_kata`), `aturan`, `jumlah_keyword`.
- `synonyms.csv`: `kata_utama`, `varian`. Saat normalisasi, setiap varian diganti dengan kata utamanya.
- `stopwords.csv`: `kata`, `bahasa` (`id` atau `en`).
- `lecturers.csv`: `lecturer_id`, `keahlian` (dipisah koma), `kuota`.
- `expertise_terms.csv` dan `topic_groups.csv`: satu baris per pasangan label–kata kunci.
- `recommendation_categories.csv`: `pemicu` dipisah titik koma; `is_default` = 1 untuk kategori cadangan.
- `checking_recommendations.csv`: `checking_id` merujuk ke `checking_history.id`.
- `uat_scenario_summary.csv`: `berhasil`, `berhasil_dengan_bantuan`, dan `gagal` adalah jumlah responden; `rata_kemudahan_1_5` adalah rata-rata skala kemudahan.
- `uat_acceptance_summary.csv`: sebaran skor 1–5, rata-rata keseluruhan, dan rata-rata per peran.

## Aturan penilaian ringkas

- **Status kemiripan:** ditolak bila kemiripan ≥ 80%, revisi bila 50–79%.
- **Status kelayakan:** sangat layak bila skor ≥ 80, layak dengan revisi bila 60–79, tidak layak bila < 60.
- **Status akhir:** diambil dari hasil yang paling berat antara kemiripan dan kelayakan.
- **Bobot dasar** hybrid similarity (`parameters.csv`): Cosine TF-IDF 0,35; Jaccard 0,40; Levenshtein 0,20; Similar Text 0,05. Pembobotan adaptif memakai α = 0,5.

## Sumber dan pemrosesan

1. `skripsi_titles`, `checking_history`, dan `checking_recommendations` diekspor dari dump MySQL rilis Increment 1.
2. Keyword, sinonim, stopword, keahlian dosen, kelompok topik, bank rekomendasi, dan parameter diambil dari seeder dan konfigurasi aplikasi DeepMatch (Laravel 13).
3. `judul_normal` dan `judul_hash` dihitung dengan kelas `TextNormalizer` aplikasi, memakai kamus sinonim bawaan dan Sastrawi 1.2.0.
4. Rekap UAT dihitung dari jawaban formulir pilot UAT (7 responden: 3 mahasiswa, 3 dosen, 1 admin prodi, 21 Oktober 2026).

## Privasi

Dataset ini **tidak memuat** nama mahasiswa, NPM, NIP, nama responden, alamat IP, hash password admin, IPK, atau tanggal lahir.

- Nama penulis judul diganti pseudonim `author_id`.
- Nama dosen diganti ID `L01`–`L16`; hanya bidang keahlian dan kuota yang dipertahankan.
- Data mahasiswa hanya disajikan sebagai jumlah per angkatan.
- Responden UAT menyetujui jawabannya dipakai **dalam bentuk rekap tanpa nama**, sehingga yang disertakan hanya rekap dan jawaban terbuka tanpa kode responden.

Karena hanya ada satu responden admin prodi, rekap untuk peran tersebut sama dengan jawaban satu orang.

## Keterbatasan

- Dengan kamus sinonim bawaan, corpus berisi **294 judul unik** (8 judul kembar). Laporan penelitian menyebut 293 judul unik; selisih satu judul kemungkinan berasal dari kamus sinonim di server produksi yang sudah ditambah admin.
- Kasus uji evaluasi (1.758 kasus berbasis aturan dengan validasi silang 5 × 3) dan 84 parafrase independen **belum disertakan**.
- Status dan skor pada `checking_history.csv` memakai algoritma rilis awal yang memiliki kelemahan yang sudah diperbaiki di increment berikutnya.

## Sitasi

Jika memakai dataset ini, mohon sitasi artikel berikut:

> D. Naista dan A. A. S. Gunawan, "Text Mining-Based Decision Support for Thesis Title Feasibility Evaluation Using Adaptive-Weighted Hybrid Similarity," *2026 8th International Conference on Informatics, Multimedia, Cyber and Information Systems (ICIMCIS)*, Tangerang, Indonesia, 2–3 Desember 2026.

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` sebelum repositori dipublikasikan.
