# Text Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Classification/text_classification.ipynb)

Notebook praktik untuk materi klasifikasi teks, mata kuliah Text Analytics.

## Isi

Notebook ini melatih tiga model untuk menentukan sentimen sebuah teks: positif, netral, atau negatif. Ketiga model memakai fitur yang sama, yaitu TF-IDF, sehingga perbedaan hasilnya berasal dari model, bukan dari data.

Langkah-langkahnya sebagai berikut:

1. Memuat data SmSA
2. Melihat cara TF-IDF mengubah kalimat menjadi angka
3. Melatih Logistic Regression, SVM, dan Naive Bayes, lalu mengevaluasi masing-masing dengan akurasi, classification report, dan confusion matrix
4. Membandingkan ketiga model
5. Melihat kata-kata yang paling memengaruhi keputusan model
6. Membaca contoh teks yang salah diprediksi
7. Mencoba kalimat buatan sendiri

Di bagian akhir terdapat tiga latihan singkat beserta perkiraan hasilnya, sehingga Anda dapat memeriksa jawaban sendiri.

Pada data ini, SVM memberikan hasil terbaik. Naive Bayes masih memperoleh akurasi yang cukup baik, tetapi hampir tidak pernah memprediksi kelas netral. Penyebabnya dibahas di dalam notebook.

## Notebook LLM: zero-shot dan few-shot

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Classification/llm_zero_few_shot.ipynb)

`llm_zero_few_shot.ipynb` memakai LLM untuk menentukan sentimen tanpa melatih model. Ada dua cara yang dicoba: zero-shot (hanya instruksi) dan few-shot (instruksi ditambah beberapa contoh berlabel). Keduanya diuji pada 60 teks dari data uji SmSA dengan akurasi dan classification report, sama seperti model pada notebook pertama.

Model yang dipakai adalah Qwen2.5-1.5B-Instruct dari Hugging Face. Model ini gratis dan tidak memerlukan API key. Sebelum menjalankan notebook di Colab, pilih **Runtime > Change runtime type > T4 GPU** agar prosesnya tidak terlalu lama. Saat pertama kali dijalankan, model berukuran sekitar 3 GB akan diunduh terlebih dahulu.

## Cara menjalankan

Cara termudah adalah mengklik tombol **Open in Colab** di atas, lalu menjalankan sel dari atas ke bawah. Semua library yang dibutuhkan sudah tersedia di Colab, dan data SmSA diunduh secara otomatis, sehingga tidak ada berkas yang perlu diunggah.

Untuk menjalankannya di komputer sendiri:

```bash
pip install -r requirements.txt
jupyter notebook text_classification.ipynb
```

## Data

SmSA dari IndoNLU berisi ulasan dan komentar berbahasa Indonesia. Data ini sudah dibagi oleh pembuatnya menjadi 11.000 data latih dan 500 data uji.

- SmSA: https://github.com/IndoNLP/indonlu

Jika ingin membuka atau mengunduh datanya sendiri, gunakan tautan file berikut. Tautan foldernya tidak bisa dibuka (muncul 404), karena alamat `raw.githubusercontent.com` hanya bisa menampilkan file.

- Data latih: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/train_preprocess.tsv
- Data uji: https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa/test_preprocess.tsv

Output yang tersimpan di notebook dihasilkan dengan scikit-learn 1.9.1. Angka yang diperoleh dapat sedikit berbeda jika menggunakan versi lain.
