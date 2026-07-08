# Prediksi Harga Berlian Menggunakan CatBoost dan XGBoost

Proyek ini merupakan implementasi **machine learning untuk prediksi harga berlian** menggunakan pendekatan regresi. Notebook utama pada repositori ini menyajikan alur analisis data secara end-to-end, mulai dari pemuatan data, pembersihan data, eksplorasi data, prapemrosesan fitur, pelatihan model, hingga evaluasi performa model.

Fokus utama proyek adalah membangun model prediksi harga berlian yang mampu memanfaatkan kombinasi fitur numerik dan kategorikal untuk menghasilkan estimasi harga yang akurat. Model yang digunakan dalam notebook ini adalah **CatBoost Regressor** dan **XGBoost Regressor**, dua algoritma boosting yang umum dipakai untuk permasalahan regresi pada data tabular.

---

## Tujuan Proyek

Proyek ini dibuat untuk:

- menganalisis karakteristik data berlian yang digunakan dalam proses pemodelan,
- melakukan pembersihan dan persiapan data agar siap digunakan pada model machine learning,
- membangun model regresi untuk memprediksi harga berlian,
- membandingkan performa model yang digunakan,
- memberikan gambaran alur kerja proyek data science dari tahap awal hingga evaluasi hasil.

---

## Isi Repositori

Repositori ini berisi file-file berikut:

### 1. `Doldat_Final.ipynb`
Notebook utama yang memuat seluruh proses analisis dan pemodelan. Secara umum isi notebook mencakup:

- **Import library** yang digunakan untuk pengolahan data, visualisasi, dan machine learning.
- **Pemuatan dataset** data latih dan data uji.
- **Pembersihan data (data cleaning)**, seperti:
  - menghapus kolom yang tidak diperlukan,
  - menangani nilai yang tidak konsisten,
  - mengganti penanda missing value,
  - menyiapkan format data agar sesuai untuk analisis.
- **Eksplorasi data (Exploratory Data Analysis / EDA)** untuk memahami distribusi variabel, hubungan antar fitur, dan pola pada data.
- **Prapemrosesan fitur** sebelum pemodelan.
- **Pelatihan model regresi** menggunakan:
  - **CatBoost Regressor**
  - **XGBoost Regressor**
- **Evaluasi performa model** untuk melihat seberapa baik model memprediksi harga berlian.
- **Perbandingan hasil model** sebagai dasar pemilihan model yang lebih baik.

### 2. `README.md`
Dokumentasi proyek yang menjelaskan tujuan, isi notebook, struktur repositori, serta cara menjalankan proyek.

### 3. `requirements.txt`
Daftar dependensi Python yang dibutuhkan untuk menjalankan notebook.

### 4. `.gitignore`
File konfigurasi Git untuk mengabaikan file atau folder yang tidak perlu diunggah ke repositori.

---

## Alur Pengerjaan dalam Notebook

Berikut gambaran alur kerja yang dilakukan pada notebook:

### 1. Memuat Data
Data latih dan data uji dibaca ke dalam notebook untuk keperluan analisis dan pemodelan.

### 2. Pembersihan Data
Tahap ini bertujuan memastikan kualitas data sebelum digunakan dalam model. Proses yang dilakukan dapat mencakup:
- penghapusan kolom indeks atau kolom yang tidak relevan,
- penyesuaian format nilai kategorikal,
- penanganan missing value,
- pengecekan duplikasi atau inkonsistensi data.

### 3. Eksplorasi Data
Notebook kemudian melakukan eksplorasi data untuk memahami:
- distribusi harga berlian,
- karakteristik fitur-fitur yang tersedia,
- hubungan antara variabel input dengan target harga,
- potensi pola atau anomali dalam data.

### 4. Prapemrosesan Fitur
Sebelum data dimasukkan ke model, fitur disiapkan agar sesuai dengan kebutuhan algoritma regresi. Tahap ini penting agar model dapat belajar dari data dengan lebih baik.

### 5. Pemodelan
Notebook membangun model prediksi harga berlian menggunakan dua algoritma utama:

#### CatBoost Regressor
CatBoost merupakan algoritma gradient boosting yang dirancang untuk menangani fitur kategorikal dengan baik serta mampu memberikan performa yang kuat pada data tabular.

#### XGBoost Regressor
XGBoost adalah algoritma boosting berbasis decision tree yang populer karena efisien, cepat, dan sering memberikan performa tinggi pada kompetisi maupun proyek machine learning.

### 6. Evaluasi Model
Setelah model dilatih, dilakukan evaluasi untuk menilai performa prediksi. Tahap ini digunakan untuk mengetahui model mana yang lebih baik dalam memprediksi harga berlian berdasarkan data yang tersedia.

---

## Teknologi yang Digunakan

Proyek ini menggunakan ekosistem Python untuk analisis data dan machine learning, di antaranya:

- **Python**
- **Pandas** — manipulasi dan pembersihan data
- **NumPy** — komputasi numerik
- **Matplotlib** dan **Seaborn** — visualisasi data
- **Scikit-learn** — utilitas evaluasi dan preprocessing
- **XGBoost** — model regresi boosting
- **CatBoost** — model regresi boosting untuk data tabular

---

## Struktur Proyek

```bash
.
├── Doldat_Final.ipynb      # Notebook utama analisis dan pemodelan
├── README.md               # Dokumentasi proyek
├── requirements.txt        # Daftar dependensi Python
└── .gitignore              # File yang diabaikan Git
```

---

## Cara Menjalankan Proyek

### 1. Clone repositori
```bash
git clone <url-repositori>
cd <nama-folder-repositori>
```

### 2. Buat virtual environment (opsional tetapi disarankan)
```bash
python -m venv venv
```

Aktivasi virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### 3. Install dependensi
```bash
pip install -r requirements.txt
```

### 4. Jalankan Jupyter Notebook
```bash
jupyter notebook
```

Lalu buka file **`Doldat_Final.ipynb`** dan jalankan sel secara berurutan.

---

## Hasil yang Diharapkan dari Proyek

Melalui notebook ini, pengguna dapat memahami bagaimana sebuah proyek prediksi harga berlian dibangun secara sistematis, mulai dari data mentah hingga model machine learning yang siap dievaluasi. Repositori ini juga dapat digunakan sebagai referensi pembelajaran untuk:

- proyek regresi pada data tabular,
- workflow data science end-to-end,
- penerapan CatBoost dan XGBoost pada kasus prediksi harga,
- penyusunan portofolio data science berbasis notebook.

---

## Catatan

- Pastikan seluruh library yang dibutuhkan telah terpasang.
- Jika notebook menggunakan file dataset eksternal seperti data latih dan data uji, pastikan file tersebut tersedia pada path yang sesuai.
- Untuk hasil yang konsisten, jalankan notebook dari awal hingga akhir secara berurutan.

---

## Penulis

**Mohammad Wildan Firdaus Nur**  
Mahasiswa Sains Data — Portofolio proyek data science dan machine learning.

