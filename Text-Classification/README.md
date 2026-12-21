# Text Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmad-fathan/Text-Analytics/blob/main/Text-Classification/text_classification.ipynb)

Notebook praktik untuk materi klasifikasi teks, mata kuliah Text Analytics.

## Isi

Di notebook ini kita melatih tiga model untuk menebak sentimen sebuah teks: positif, netral, atau negatif. Ketiganya memakai fitur yang sama, yaitu TF-IDF, jadi kalau hasilnya berbeda, itu karena modelnya, bukan karena datanya.

Urutannya seperti ini:

1. Memuat data SmSA
2. Melihat sekilas bagaimana TF-IDF mengubah kalimat menjadi angka
3. Melatih Logistic Regression, SVM, dan Naive Bayes, lalu mengevaluasi masing-masing dengan akurasi, classification report, dan confusion matrix
4. Membandingkan ketiganya
5. Melihat kata-kata yang paling memengaruhi keputusan model
6. Membaca contoh teks yang salah ditebak
7. Mencoba kalimat buatan sendiri

Di bagian akhir ada tiga latihan singkat, lengkap dengan perkiraan hasilnya supaya Anda bisa mengecek sendiri.

Sedikit bocoran: SVM paling bagus di data ini. Naive Bayes akurasinya masih lumayan, tapi hampir tidak pernah menjawab "netral". Kenapa bisa begitu? Jawabannya ada di notebook.

## Cara menjalankan

Cara paling mudah: klik tombol **Open in Colab** di atas, lalu jalankan sel dari atas ke bawah. Semua library yang dibutuhkan sudah ada di Colab, dan data SmSA akan diunduh otomatis. Tidak ada berkas yang perlu diunggah.

Kalau ingin menjalankannya di komputer sendiri:

```bash
pip install -r requirements.txt
jupyter notebook text_classification.ipynb
```

## Data

SmSA dari IndoNLU berisi ulasan dan komentar berbahasa Indonesia. Pembuatnya sudah membagi data ini menjadi 11.000 data latih dan 500 data uji.

- SmSA: https://github.com/IndoNLP/indonlu

Output yang tersimpan di notebook dihasilkan dengan scikit-learn 1.9.1. Kalau Anda memakai versi lain, angkanya bisa sedikit berbeda.
