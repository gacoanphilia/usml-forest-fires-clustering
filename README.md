# Clustering Kondisi Kebakaran Hutan di Taman Nasional Montesinho
 
**FINAL PROJECT UNSUPERVISED MACHINE LEARNING**
**Program Studi**: S-1 Sains Data
**Semester**: Gasal 2026/2027
 
**Dosen Pengampu**:
1. Shofi Andari, S.Stat., M.Si., Ph.D.
2. Dr. Santi Wulan Purnami, S.Si., M.Si.
 
**Anggota Kelompok 13**
 
| No | Nama | NRP | Kontribusi |
|----|------|-----|------------|
| 1 | Ghalib Ibrahim Zardy | 5052231028 | Pembuatan Persiapan/Draf Penugasan |
| 2 | Dewa Putra Yuda | 5052241012 | Analisis Notebook: Evaluasi & Repositori |
| 3 | George Eldzen Edison | 5052241024 | Persiapan Data & Perbandingan Pendekatan |
| 4 | Riska Karina Tarigan | 5052241028 | Analisis Rekomendasi & Inisiasi Infografis |
 
## Tujuan Proyek
 
Proyek ini mengelompokkan kejadian kebakaran hutan di Taman Nasional Montesinho (Portugal) berdasarkan kondisi meteorologi dan indeks kekeringan bahan bakar saat kejadian. Pertanyaan analisisnya: tipe kondisi lingkungan apa saja yang muncul saat kebakaran terjadi?
 
Hasilnya dapat membantu pengelola hutan menyusun kesiagaan dan pencegahan yang berbeda untuk tiap tipe kondisi.
 
### Temuan Utama
 
1. **Dua tipe kondisi.** K-Means dengan k = 2 memisahkan kejadian menjadi musim panas-kering (395 catatan, seluruhnya Juni s.d. Oktober) dan dingin dengan bahan bakar basah (118 catatan, 96 di antaranya November s.d. Mei).
2. **Pembagian stabil.** Solusinya stabil terhadap inisialisasi (ARI 0,995) dan perubahan sampel (ARI 0,984 pada subsampel 80%). Metode Ward menghasilkan pembagian yang serupa (ARI 0,848).
3. **Tetap muncul di seluruh taman.** Model yang dilatih pada satu wilayah taman menghasilkan pembagian yang hampir sama pada wilayah lain (ARI 0,949 s.d. 1,000).
 
## Sumber Data
 
- **Dataset:** Forest Fires, UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/162/forest+fires
- **Sitasi:** P. Cortez and A. Morais. A Data Mining Approach to Predict Forest Fires using Meteorological Data. In J. Neves, M. F. Santos and J. Machado Eds., New Trends in Artificial Intelligence, Proceedings of the 13th EPIA 2007, Guimaraes, Portugal, pp. 512 s.d. 523, 2007.
- **Berkas:** `data/forestfires.csv` (517 baris) dan `data/forestfires.names` (deskripsi atribut dari UCI). Dataset dipakai sesuai ketentuan UCI, yaitu untuk riset dengan mencantumkan sitasi di atas.
 
## Kesesuaian Dataset
 
Dataset dipilih berdasarkan ketentuan tugas berikut:
 
| Ketentuan | Keterangan dataset | Status |
|---|---|---|
| Minimal 500 baris (minimal 200) | 517 baris, 513 setelah menghapus 4 duplikat | Terpenuhi |
| Minimal 8 variabel yang relevan | 13 kolom; 7 fitur cuaca ditambah `rain` dan `area` dipertimbangkan | Terpenuhi |
| Minimal 5 variabel numerik | 11 variabel numerik | Terpenuhi |
| 1–3 variabel kategorik | 2 (`month`, `day`) | Terpenuhi |
| Ada observasi langka atau tidak biasa | `area` hingga 1090,84 ha; `rain` hanya 8 baris di atas 0; FFMC hingga 18,7 | Terpenuhi |
| Observasi heterogen | Kondisi cuaca dan bahan bakar bervariasi antarmusim | Terpenuhi |
| Data tidak lengkap atau bermasalah, tetap bisa dipakai | Tidak ada missing values; 4 duplikat dihapus; beberapa variabel sangat miring | Terpenuhi |
 
## Tautan Notebook
 
Notebook analisis lengkap (sudah dijalankan, output tersimpan):
https://github.com/gacoanphilia/usml-forest-fires-clustering/blob/main/notebooks/forest_fires_clustering.ipynb
 
## Cara Menjalankan Analisis
 
1. **Clone repositori ini:**
```bash
git clone https://github.com/gacoanphilia/usml-forest-fires-clustering.git
cd usml-forest-fires-clustering
```
 
2. **Buat virtual environment dan install dependensi** (Python 3.12, versi yang dipakai saat analisis):
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
`requirements.txt` sudah memuat Jupyter Notebook, sehingga perintah di langkah 3 langsung bisa dipakai.
 
3. **Buka dan jalankan notebook** dari atas ke bawah:
```bash
jupyter notebook notebooks/forest_fires_clustering.ipynb
```
Notebook membaca data dari `data/forestfires.csv`. Notebook bisa dijalankan dari folder root repositori maupun dari folder `notebooks/`. Sel terakhir menyimpan grafik bukti untuk infografis sebagai `bukti_infografis.png` di folder tempat notebook dijalankan.
 
## Struktur Direktori
 
```
usml-forest-fires-clustering/
├── README.md                 # file ini
├── LICENSE                   # MIT, untuk kode dan notebook
├── requirements.txt          # daftar package Python yang digunakan
├── .gitignore
├── data/
│   ├── forestfires.csv       # dataset UCI
│   └── forestfires.names     # deskripsi atribut dari UCI
└── notebooks/
    └── forest_fires_clustering.ipynb   # notebook analisis utama
```
 
## Lisensi
 
- **Kode dan notebook** berlisensi MIT (lihat `LICENSE`).
- **Data** di folder `data/` berasal dari UCI Machine Learning Repository dan mengikuti ketentuan sumbernya. Lisensi MIT tidak berlaku untuk data ini. Ketentuan pakai data mengikuti halaman dataset UCI, dengan sitasi sebagaimana tercantum di atas.
 
## Deklarasi Penggunaan AI
 
- **Alat AI:** Claude (Anthropic)
- **Tujuan penggunaan:** membantu menyusun dan menjalankan notebook, menelusuri galat kode, dan menyunting teks README.
- **Bagian yang dibantu:** notebook analisis dan README.
- **Verifikasi oleh tim:** seluruh notebook dijalankan ulang dari awal tanpa error. Angka di infografis dan README dicocokkan dengan output notebook. Tim bertanggung jawab atas seluruh kode, analisis, visualisasi, dan kesimpulan yang dikumpulkan.
 
*Repositori ini disusun sebagai pemenuhan final project mata kuliah Unsupervised Machine Learning (S-1 Sains Data, Semester Gasal 2026/2027).*