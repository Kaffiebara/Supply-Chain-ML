# 📦 E-Commerce Supply Chain: Prediksi Risiko Keterlambatan Pengiriman

Proyek ini bertujuan untuk membangun *Machine Learning Pipeline* yang dapat memprediksi risiko keterlambatan pengiriman barang (*Late Delivery Risk*) pada operasi rantai pasok (*supply chain*) E-Commerce. 

Model prediktif yang dibangun diharapkan dapat membantu perusahaan mengidentifikasi pesanan mana yang berisiko terlambat, sehingga tindakan preventif dapat dilakukan untuk menjaga kepuasan pelanggan.

---

## 📂 Struktur Repositori

Repositori ini terdiri dari dua *notebook* utama yang memisahkan antara tahap eksplorasi analitik dan tahap pemodelan komputasional:

*   **`01_eda.ipynb`**: *Notebook* untuk **Exploratory Data Analysis (EDA)**. Berisi pemuatan data, statistik deskriptif, pengecekan tipe data, serta visualisasi distribusi variabel target dan atribut numerik utama.
*   **`02_pipeline.ipynb`**: *Notebook* untuk **Machine Learning Pipeline**. Skrip *end-to-end* yang bersih dan terstruktur untuk memproses data dari mentah hingga menjadi model prediktif, lengkap dengan metrik evaluasi dan analisis fitur penting (*Feature Importance*).

---

## 🛠️ Alur Kerja (Machine Learning Pipeline)

*Pipeline* yang dibangun dalam `02_pipeline.ipynb` mencakup tahapan *best practices* berikut:

1.  **Data Cleaning & Feature Selection**: Menghapus 23 kolom yang mengandung data pribadi (PII), redundan, *zero-variance*, dan *data leakage* (kebocoran data masa depan).
2.  **Imputasi Missing Values**: Mengisi data yang kosong menggunakan median (numerik) dan modus (kategorik).
3.  **Rare Category Grouping**: Mencegah ledakan dimensi (*curse of dimensionality*) dengan mengelompokkan kota (*Customer City* & *Order City*) di luar top 100 menjadi kategori 'Other'.
4.  **Categorical Encoding**: Menerapkan *Label Encoding* untuk fitur berkardinalitas tinggi (>10 unik) dan *One-Hot Encoding* untuk sisanya.
5.  **Scaling & Normalization**: Menggunakan pendekatan komparatif antara *Min-Max Scaler* dan *Z-Score Standardization*.
6.  **Modeling**: Melatih algoritma **Random Forest Classifier** dengan penyesuaian parameter untuk menangani data yang sedikit tidak seimbang (*imbalanced*).
7.  **Evaluation**: Mengevaluasi model menggunakan metrik F1-Score, AUC-ROC, Accuracy, Precision, dan Recall.

---

## 📊 Hasil dan Evaluasi Model

Berdasarkan hasil perbandingan, normalisasi dengan *Min-Max* maupun *Z-Score* memberikan performa yang identik pada model Random Forest.

**Metrik Performa:**
*   **F1-Score**: ~0.69
*   **AUC-ROC**: ~0.80
*   **Accuracy**: ~0.71

**Faktor Utama Penentu Keterlambatan (Feature Importance):**
Berdasarkan hasil diagnostik model, atribut yang paling memengaruhi keterlambatan pengiriman adalah:
1.  *Days for shipment (scheduled)*
2.  *Shipping Mode* (terutama pengiriman standar)
3.  Lokasi geografis (*Latitude/Longitude*)

---

## 💻 Cara Menggunakan Repositori Ini

1.  *Clone* repositori ini ke komputer lokal Anda:
    ```bash
    git clone [https://github.com/username-anda/nama-repo-anda.git](https://github.com/username-anda/nama-repo-anda.git)
    ```
2.  Pastikan Anda memiliki *dataset* **DataCo Supply Chain Dataset**. Jika menggunakan Google Colab, sesuaikan `data_path` pada bagian `CONFIG` di dalam *notebook* agar mengarah ke lokasi file CSV Anda.
3.  Instal *library* Python yang dibutuhkan:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```
4.  Jalankan `01_eda.ipynb` terlebih dahulu untuk melihat wawasan data.
5.  Jalankan `02_pipeline.ipynb` untuk melatih dan mengevaluasi model.

---

## 🛠️ Teknologi yang Digunakan
*   **Bahasa**: Python 3
*   **Data Manipulation**: Pandas, NumPy
*   **Machine Learning**: Scikit-Learn
*   **Data Visualization**: Matplotlib, Seaborn
*   **Environment**: Google Colab / Jupyter Notebook
