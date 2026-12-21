# Tugas: Word Embeddings untuk Ulasan Berbahasa Indonesia

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Representation/Assignment/tugas_word_embeddings.ipynb)

Tugas praktik untuk materi word embeddings, mata kuliah Text Analytics. Tingkat kesulitan: mudah. Semua kode sudah disediakan di notebook; tugas Anda adalah menjalankannya, membaca hasilnya, dan menjelaskan apa yang Anda lihat.

## Studi kasus

Sebuah platform ulasan di Indonesia menerima ribuan ulasan setiap hari. Timnya ingin tahu: apakah word embedding lebih baik daripada TF-IDF untuk mengenali sentimen ulasan?

## Dataset

SmSA dari IndoNLU: ulasan berbahasa Indonesia dengan label `positive`, `neutral`, atau `negative`. Terdiri atas 11.000 ulasan latih dan 500 ulasan uji. Data dibaca langsung dari GitHub oleh notebook, jadi tidak ada berkas yang perlu diunggah.

- Sumber: https://github.com/IndoNLP/indonlu

Jika ingin membuka atau mengunduh datanya sendiri, gunakan tautan file berikut. Tautan foldernya tidak bisa dibuka (muncul 404), karena alamat `raw.githubusercontent.com` hanya bisa menampilkan file.

- Data latih: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/train_preprocess.tsv
- Data uji: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/test_preprocess.tsv

## Tugas

1. **Muat dan jelajahi data.** Tampilkan jumlah ulasan untuk setiap label dan cetak tiga contoh ulasan.
2. **Tetangga Word2Vec.** Latih Word2Vec dengan kode yang tersedia. Tampilkan 5 kata terdekat dari "enak", "mahal", dan satu kata pilihan Anda. Apakah hasilnya masuk akal? Jawab dalam 1 sampai 2 kalimat.
3. **fastText dan salah ketik.** Latih FastText dengan mengganti satu kata pada kode. Cari kata "enaaak" di kedua model. Model mana yang bisa menjawab, dan mengapa?
4. **Bandingkan classifier.** Jalankan kode klasifikasi untuk TF-IDF dan Word2Vec. Salin nilai accuracy dan macro F1 ke tabel hasil.
5. **Refleksi singkat.** Dalam 100 sampai 200 kata: metode mana yang skornya lebih tinggi, dan satu alasan mengapa.

## Cara mengerjakan

1. Klik tombol **Open in Colab** di atas.
2. Pilih **File > Save a copy in Drive** agar perubahan Anda tersimpan.
3. Jalankan sel dari atas ke bawah dan isi bagian bertanda **Jawaban**.

## Pengumpulan

- Satu notebook Colab (`.ipynb`) dengan semua output terlihat.
- Jawaban dan refleksi ditulis di sel markdown pada notebook.
- Dikerjakan secara individu. Berdiskusi boleh, tetapi jawaban harus tulisan Anda sendiri.
- Tenggat dan cara pengumpulan diumumkan di kelas.

## Penilaian

| Kriteria | Poin |
|---|---|
| Muat dan jelajahi data (tugas 1) | 15 |
| Tetangga Word2Vec dan komentar (tugas 2) | 25 |
| fastText dan uji salah ketik (tugas 3) | 20 |
| Tabel hasil (tugas 4) | 20 |
| Refleksi (tugas 5) | 20 |
| **Total** | **100** |

## Referensi

- Purwarianti, A., & Crisdayanti, I. A. P. A. (2019). Improving Bi-LSTM performance for Indonesian sentiment analysis using paragraph vector. *ICAICTA 2019*.
- Wilie, B., Vincentio, K., Winata, G. I., Cahyawijaya, S., Li, X., Lim, Z. Y., et al. (2020). IndoNLU: Benchmark and resources for evaluating Indonesian natural language understanding. *AACL-IJCNLP 2020*, 843–857.
