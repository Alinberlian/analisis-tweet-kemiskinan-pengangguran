# Analisis Tweet Kemiskinan dan Pengangguran di Indonesia

Proyek analisis teks terhadap tweet berbahasa Indonesia yang membahas dua isu sosial-ekonomi: **kemiskinan** dan **pengangguran**. Data dikumpulkan dari Twitter/X menggunakan `tweet-harvest`, dibersihkan, lalu dianalisis dan divisualisasikan untuk melihat topik dan kecenderungan opini publik.

## Tujuan

1. Mengumpulkan tweet berbahasa Indonesia yang mengandung kata kunci tertentu.
2. Membersihkan data dari noise (retweet, duplikat, URL, mention, hashtag, angka, tanda baca).
3. Menyajikan hasil analisis dalam bentuk word cloud, diagram batang, dan perbandingan kata positif vs negatif.

## Isi Repository

| File | Deskripsi |
|------|-----------|
| `kemiskinan.ipynb` | Analisis tweet dengan kata kunci **"miskin"** |
| `pengangguran.ipynb` | Analisis tweet dengan kata kunci **"pengangguran"** |

## Pengumpulan Data

| | Kemiskinan | Pengangguran |
|---|---|---|
| Kata kunci | `miskin` | `pengangguran` |
| Periode | 2024-01-01 s.d. 2025-07-02 | 2024-01-01 s.d. 2025-07-02 |
| Bahasa | Indonesia (`lang:id`) | Indonesia (`lang:id`) |
| Batas pengambilan | 1.000 tweet | 5.000 tweet |
| Tab | LATEST | LATEST |
| Output | `kemiskinan.csv` | `pengangguran.csv` |

## Alur Analisis

1. **Crawling data** menggunakan [tweet-harvest](https://github.com/helmisatria/tweet-harvest) (berbasis Node.js).
2. **Membaca data** ke dalam pandas DataFrame.
3. **Pembersihan data**
   - Menghapus retweet (RT)
   - Menghapus tweet duplikat berdasarkan `id_str`
   - Menghapus URL, @mention, hashtag, angka, dan tanda baca
   - Mengubah teks menjadi huruf kecil
4. **Tokenisasi dan penghapusan stopword**
5. **Visualisasi**
   - Word cloud
   - Diagram batang 20 kata teratas
   - Perbandingan frekuensi kata positif vs negatif (berbasis daftar kata/leksikon sederhana)

## Teknologi

- Python
- Pandas
- Matplotlib
- WordCloud
- Node.js dan tweet-harvest (untuk crawling)
- Google Colab / Jupyter Notebook

## Cara Menjalankan

1. Clone repository ini:
   ```bash
   git clone https://github.com/Alinberlian/analisis-tweet-kemiskinan-pengangguran.git
   cd analisis-tweet-kemiskinan-pengangguran
   ```
2. Buka notebook di Google Colab atau Jupyter Notebook.
3. Siapkan **Twitter auth token** milik kamu sendiri, lalu isi pada variabel `twitter_auth_token` di bagian awal notebook.
4. Jalankan sel secara berurutan dari atas ke bawah.

> **Catatan:** Jangan pernah mengunggah auth token ke GitHub. Simpan token secara lokal atau gunakan environment variable / Colab Secrets.

## Catatan

- Hasil analisis bergantung pada tweet yang berhasil dikumpulkan pada saat crawling, sehingga jumlah data dapat berbeda jika dijalankan ulang.
- Analisis sentimen pada notebook ini menggunakan pendekatan daftar kata positif dan negatif sederhana, sehingga belum menangkap konteks kalimat seperti sarkasme atau negasi.
- Data digunakan untuk keperluan akademik dan pembelajaran.

## Penulis

**Berlian Mumtajmia Lahudin**
