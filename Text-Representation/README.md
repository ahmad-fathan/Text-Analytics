# Text Representation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Representation/text_representation.ipynb)

Notebook praktik untuk materi representasi teks (feature engineering), mata kuliah Text Analytics.

## Isi

`text_representation.ipynb` memperlihatkan bagaimana teks diubah menjadi fitur numerik dengan tiga metode, memakai contoh empat ulasan pendek berbahasa Indonesia:

1. Contoh korpus dan tokenisasi
2. Bag-of-Words: kosakata, matriks dokumen-term, sparsity, dokumen baru, n-gram
3. TF-IDF: rumus, perhitungan manual, `TfidfVectorizer` (IDF yang dihaluskan dan normalisasi L2), kata dengan bobot tertinggi
4. Word2Vec: pelatihan skip-gram pada ulasan SmSA, vektor kata, kata yang berdekatan, peta kata (scatter plot hasil PCA), kata di luar kosakata, vektor dokumen dari rata-rata vektor kata
5. Perbandingan ketiga representasi: ukuran matriks, proporsi nol, dan cosine similarity antardokumen
6. Ringkasan

Klasifikasi dan evaluasi model tidak dicakup; keduanya dibahas pada materi berikutnya.

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook text_representation.ipynb
```

Untuk membuka notebook di Google Colab, klik tombol **Open in Colab** di atas, atau buka tautan berikut:
https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Representation/text_representation.ipynb

Di Colab, jalankan sel dari atas ke bawah. Sel pertama memasang `gensim` dan `adjustText` (untuk merapikan label pada scatter plot), yang belum tersedia di Colab. Data SmSA diunduh otomatis, sehingga tidak ada berkas yang perlu diunggah.

## Tugas

Tugas praktik untuk materi ini ada di folder [`Assignment`](Assignment/): ringkasan tugas di `Assignment/README.md` dan notebook awal `Assignment/tugas_word_embeddings.ipynb` (bisa dibuka langsung di Google Colab).

## Data

Bagian 1 sampai 3 memakai empat kalimat contoh yang ditulis di dalam notebook. Bagian 4 melatih Word2Vec pada data latih SmSA (11.000 ulasan dan komentar berbahasa Indonesia). Berkas ini diunduh otomatis saat notebook dijalankan dan disimpan di folder `data/` (tidak ikut disimpan di repositori):

- SmSA: https://github.com/IndoNLP/indonlu

Jika ingin membuka atau mengunduh datanya sendiri, gunakan tautan file berikut. Tautan foldernya tidak bisa dibuka (muncul 404), karena alamat `raw.githubusercontent.com` hanya bisa menampilkan file.

- Data latih: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/train_preprocess.tsv
- Data uji: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/test_preprocess.tsv

Keluaran yang tersimpan di notebook dihasilkan dengan gensim 4.4.0 dan scikit-learn 1.9.1. Angka Word2Vec dapat sedikit berbeda pada versi atau mesin lain.
