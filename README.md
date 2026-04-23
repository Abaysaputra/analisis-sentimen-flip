# Analisis Sentimen Ulasan Aplikasi Flip

Proyek ini bertujuan untuk membangun model **analisis sentimen** terhadap ulasan aplikasi **Flip** yang diambil dari Google Play Store. Dataset yang digunakan terdiri dari **10.000 sampel acak** hasil scraping, lengkap dengan skor rating (1–5) dan teks ulasan.

## Tahapan Proyek

Beberapa tahapan utama yang dilakukan dalam proyek ini:

- **Pengambilan Data**
  - Scraping ulasan aplikasi Flip dari Google Play Store menggunakan `google-play-scraper`.
  - Penyimpanan data dalam bentuk CSV (`reviews_flip.csv`) yang berisi kolom `content` (teks ulasan) dan `score` (rating bintang).

- **Eksplorasi Data**
  - Pengecekan struktur dan informasi dasar dataset (jumlah baris, kolom, tipe data).
  - Visualisasi **distribusi skor ulasan** untuk melihat dominasi ulasan positif/negatif sebelum pemodelan.

- **Praproses Teks**
  - Normalisasi teks: lowercase, menghapus URL, mention, hashtag, dan karakter non-alfanumerik.
  - Tokenisasi (pemecahan kalimat menjadi kata).
  - Penghapusan stopword bahasa Indonesia menggunakan daftar pada `stopwordbahasa.csv`.
  - Stemming dengan library **Sastrawi**.
  - Pelabelan sentimen berdasarkan skor:
    - Skor 1–2 → **negatif**
    - Skor 3 → **netral**
    - Skor 4–5 → **positif**

- **Penyeimbangan Kelas (Balancing)**
  - Mengatasi ketidakseimbangan jumlah data antar kelas sentimen.
  - Menggunakan kombinasi **undersampling** dan **oversampling** sehingga kelas positif, netral, dan negatif memiliki jumlah data yang lebih seimbang.

- **Ekstraksi Fitur**
  - **TF-IDF** (`TfidfVectorizer`) untuk merepresentasikan teks sebagai vektor berbasis frekuensi kata.
  - **Word2Vec** (`gensim`) untuk membentuk representasi **word embedding** dan mengubah setiap dokumen menjadi vektor dengan cara merata-ratakan embedding kata.

- **Pelatihan dan Evaluasi Model**
  - Empat skema kombinasi algoritma dan metode ekstraksi fitur:
    1. Logistic Regression + TF-IDF (80/20)
    2. Random Forest + Word2Vec (80/20)
    3. SVM + TF-IDF (70/30)
    4. Deep Learning (Sequential Model) + TF-IDF (80/20)
  - Evaluasi menggunakan metrik:
    - **Akurasi**
    - **Presisi**
    - **Recall**
    - **F1-Score**
  - Penyimpanan model terbaik dan objek TF-IDF dalam bentuk file (`.h5`, `.pkl`) untuk keperluan deployment/inference.

- **Inference (Pengujian pada Ulasan Baru)**
  - Menyusun beberapa contoh kalimat ulasan baru terkait penggunaan aplikasi Flip (positif, netral, negatif).
  - Melakukan praproses yang sama (normalisasi, tokenisasi, stopword removal, stemming).
  - Mengubah teks menjadi vektor menggunakan TF-IDF yang sudah dilatih.
  - Menggunakan model terbaik untuk **memprediksi label sentimen** dari setiap ulasan baru.

## Hasil Akhir

Secara umum, seluruh kombinasi model menunjukkan performa yang baik dengan **akurasi di atas 86%**. Dua skema dengan performa paling tinggi adalah:

- **Deep Learning + TF-IDF (80/20)** dengan akurasi dan F1-Score sekitar **0,91**.
- **Random Forest + Word2Vec (80/20)** dengan akurasi dan F1-Score sekitar **0,90**.

Untuk kebutuhan implementasi praktis:

- **Deep Learning + TF-IDF (80/20)** direkomendasikan sebagai **model utama** ketika prioritasnya adalah akurasi setinggi mungkin.
- **Random Forest + Word2Vec (80/20)** dapat digunakan sebagai **model alternatif** yang lebih ringan dan lebih mudah di-deploy, namun tetap memiliki performa yang sangat kompetitif.

## Teknologi dan Library Utama

Proyek ini menggunakan beberapa library Python, di antaranya:

- `google-play-scraper` – scraping ulasan dari Google Play Store
- `pandas`, `numpy` – manipulasi dan analisis data
- `matplotlib`, `seaborn`, `wordcloud` – visualisasi data
- `Sastrawi` – stemming bahasa Indonesia
- `scikit-learn` – TF-IDF, model klasik (Logistic Regression, Random Forest, SVM), dan metrik evaluasi
- `gensim` – Word2Vec
- `keras` / `tensorflow` – model Deep Learning
- `nltk` – utilitas NLP tambahan
- `joblib` – penyimpanan dan pemanggilan kembali model

---

Proyek ini disusun sebagai bagian dari **Submission 1 – Belajar Fundamental Deep Learning** pada platform **Dicoding Indonesia**, dalam rangka program **Coding Camp 2025 by DBS Foundation**.