# Proyek Klasifikasi Gambar: Intel Image Classification

Proyek ini adalah submission untuk pelatihan machine learning/klasifikasi gambar (Dicoding). Proyek ini berfokus pada pengembangan model *machine learning* untuk mengklasifikasikan pemandangan alam dan perkotaan ke dalam 6 kategori yang berbeda menggunakan dataset Intel Image Classification.

## 👤 Informasi Pembuat
- **Nama:** Mohd.Musyaffa Alief Athallah

## 📝 Deskripsi Proyek
Model pada proyek ini dilatih untuk mengenali gambar dan mengklasifikasikannya ke dalam 6 kelas, yaitu:
1. `buildings` (Bangunan)
2. `forest` (Hutan)
3. `glacier` (Gletser)
4. `mountain` (Gunung)
5. `sea` (Laut)
6. `street` (Jalanan)

Dataset yang digunakan berasal dari dataset **Intel Image Classification** yang diunduh melalui Kaggle. Dataset ini memuat sekitar 14.000+ gambar untuk proses *training* dan ribuan gambar lainnya untuk *testing*.

## 🏗️ Arsitektur Model
Model ini memanfaatkan metode **Transfer Learning** dipadukan dengan arsitektur CNN khusus. Rincian arsitekturnya adalah sebagai berikut:
- **Base Model:** MobileNetV2 (dengan pre-trained weights dari ImageNet, lapisan atas dihapus).
- **Custom Layers:**
  - `Conv2D` (512 filter) + `BatchNormalization` + `MaxPooling2D` + `Dropout`
  - `Conv2D` (256 filter) + `BatchNormalization` + `Dropout`
  - `GlobalAveragePooling2D`
  - `Dense` (256 unit) + `BatchNormalization` + `Dropout`
  - `Dense` (Output layer dengan 6 unit & aktivasi `softmax`)

Proses *training* dilakukan dalam dua fase:
1. **Fase 1 (Feature Extraction):** *Base model* dibekukan (*frozen*), hanya melatih *custom layers*.
2. **Fase 2 (Fine-Tuning):** Beberapa layer terakhir dari *base model* dibuka (*unfrozen*) untuk dilatih bersama dengan *learning rate* yang lebih kecil agar model lebih beradaptasi dengan dataset.

## 📊 Hasil Evaluasi
Berdasarkan hasil pengujian, model menunjukkan performa yang sangat baik dengan hasil sebagai berikut:
- **Train Accuracy:** ~98.87%
- **Validation Accuracy:** ~93.81%
- **Test Accuracy:** ~92.79%

Model telah melewati batas kriteria akurasi yang diwajibkan (>= 85%).

## 📁 Struktur Direktori
- `submission_klasisifkasi_gambar.ipynb`: *Source code* utama berbasis Jupyter Notebook yang mencakup persiapan data, pembuatan model, *training*, dan evaluasi.
- `best_model.keras` / `best_model.h5`: Model terbaik yang telah dilatih dan disimpan.
- `saved_model/`: Model yang disimpan dalam format TensorFlow SavedModel.
- `tfjs_model/`: Model yang telah diekspor ke dalam format TensorFlow.js.
- `tflite/`: Model yang telah diekspor ke dalam format TensorFlow Lite (untuk deployment di perangkat *mobile*/*edge*).
- `requirements.txt`: Daftar dependensi atau *library* Python yang dibutuhkan untuk menjalankan proyek ini.

## ⚙️ Persyaratan (Requirements)
Proyek ini membutuhkan pustaka berikut:
- TensorFlow
- Keras
- Numpy
- Matplotlib
- Pillow (PIL)
- Kaggle API (untuk mengunduh dataset)
- TensorFlow.js (untuk konversi format web)

Anda dapat menginstal semua dependensi dengan menjalankan:
```bash
pip install -r requirements.txt
```

## 🚀 Cara Menjalankan
1. *Clone* repositori ini ke komputer lokal Anda.
2. Pastikan semua *library* yang diperlukan telah terinstal.
3. Buka file `klasifikasi_gambaripynb.ipynb` menggunakan Jupyter Notebook, JupyterLab, atau Google Colab.
4. Jalankan sel (*cells*) secara berurutan. (Pastikan koneksi internet tersedia dan API Keys Kaggle dikonfigurasi jika Anda ingin mengunduh ulang dataset).
