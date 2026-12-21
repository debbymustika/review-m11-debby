# Review Paper dan GitHub: Deteksi Berita Hoaks dari Data Teks

> **Catatan:** ini hanya contoh. Topik PlantVillage sudah dibahas di materi, jadi **jangan dipakai** untuk tugas Anda. Pilih permasalahan dan referensi Anda sendiri.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/debbymustika/review-m11-debby/blob/main/analise_sentimento_ok.ipynb)

**Nama:** Debby Mustika Waty  
**NPM:** 1052600010  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Penyebaran berita palsu (*fake news*) atau misinformasi di media sosial dan portal daring dapat menyesatkan masyarakat serta menimbulkan dampak sosial yang luas. Karena jumlah berita yang beredar setiap hari sangat besar, proses pemeriksaan fakta secara manual menjadi lambat dan membutuhkan banyak tenaga. Jika keaslian berita dapat dideteksi secara otomatis dari teksnya, penyebaran informasi palsu dapat dicegah lebih cepat.

**Jenis data:** teks

## 2. Referensi

| | |
|---|---|
| **Judul paper** | "Liar, Liar Pants on Fire": A New Benchmark Dataset for Fake News Detection |
| **Penulis & tahun** | William Yang Wang (2017) |
| **Jurnal / konferensi** | Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics (ACL 2017), Vol. 2 |
| **DOI / link paper** | https://doi.org/10.18653/v1/P17-2067 |
| **Repositori GitHub** | https://github.com/tfs4/liar_dataset |

## 3. Metode

Paper dan implementasi ini memakai **Deep Learning** (seperti *Hybrid CNN* dan *Bi-LSTM*) yang dikombinasikan dengan *Word Embedding* (misalnya GloVe). Metode ini dipilih karena mampu mempelajari pola linguistik, konteks, dan urutan kata dalam kalimat secara otomatis tanpa harus menentukan fitur kata kunci secara manual seperti pada *Machine Learning* klasik.

## 4. Alur Proses

1. **Data:** dataset **LIAR** berisi sekitar 12.836 pernyataan pendek berbahasa Inggris yang telah diberi label kebenaran oleh *fact-checker* Politifact ke dalam 6 kelas (*pants-fire, false, barely-true, half-true, mostly-true,* dan *true*).
2. **Pra-pemrosesan:** teks pernyataan dibersihkan (hapus tanda baca, ubah ke huruf kecil/*case folding*, hapus *stopwords*), lalu dilakukan tokenisasi dan *padding* agar panjang urutan kata seragam sebelum masuk ke jaringan saraf.
3. **Pemodelan:** arsitektur *deep learning* (CNN/Bi-LSTM dengan lapisan *Embedding* dan *Dropout*) dilatih menggunakan teks berita beserta metadata pendukung untuk mengklasifikasikan tingkat kebenaran pernyataan.
4. **Evaluasi:** model diuji menggunakan data uji terpisah dengan metrik akurasi, *precision*, *recall*, dan *F1-score*. Pada klasifikasi 6 kelas, akurasi *baseline* paper mencapai sekitar **27,4%** (yang menunjukkan tingginya kompleksitas deteksi hoaks multi-kelas dibandingkan klasifikasi biner).

## 5. Kelebihan

- Menyediakan dataset terbuka berskala besar dengan label yang sudah diverifikasi oleh pemeriksa fakta profesional.
- Memanfaatkan konteks teks serta metadata pendukung (seperti pembicara dan afiliasi) untuk membantu klasifikasi.
- Struktur dataset yang rapi memudahkan penelitian lanjutan dan reproduksi eksperimen.

## 6. Keterbatasan

- Dataset berbahasa Inggris sehingga tidak bisa langsung dipakai secara akurat untuk berita berbahasa Indonesia tanpa pelatihan ulang.
- Model hanya menganalisis pola bahasa dan riwayat pembicara, bukan melakukan verifikasi fakta langsung ke sumber berita tepercaya.
- Akurasi klasifikasi 6 kelas masih relatif rendah karena perbedaan antar kelas (misalnya *half-true* vs *barely-true*) sangat tipis dan subjektif.

## 7. Insight

Mendeteksi berita palsu jauh lebih sulit daripada sekadar klasifikasi teks biasa karena bahasa yang menipu sering kali ditulis menyerupai berita resmi. Untuk pengembangan ke depan, saya perlu memperhatikan kualitas dan konteks bahasa dataset (misalnya menggunakan dataset berbahasa Indonesia) serta mempertimbangkan arsitektur modern berbasis *Transformer* seperti **IndoBERT** agar pemahaman konteks kalimat lebih akurat.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** notebook klasifikasi teks dataset LIAR menggunakan Python (TensorFlow/Keras atau Scikit-Learn) di Google Colab.

<img width="2517" height="860" alt="image" src="https://github.com/user-attachments/assets/34b17f0a-ecec-438f-9d02-d3b03ecbf69b" />

*(Di sini mahasiswa menempelkan screenshot hasil, misalnya grafik akurasi atau contoh prediksi.)*

Contoh jika error:
> Muncul `ModuleNotFoundError: No module named 'tensorflow_datasets'`. Saya menambahkan sel `!pip install tensorflow-datasets`, lalu menjalankan ulang notebook dari atas. Setelah itu notebook berjalan.

## 9. Sumber

1. Wang, W. Y. (2017). "Liar, Liar Pants on Fire": A New Benchmark Dataset for Fake News Detection. *Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics (Short Papers)*, 422–426. https://doi.org/10.18653/v1/P17-2067
2. Repositori LIAR Dataset: https://github.com/tfs4/liar_dataset
