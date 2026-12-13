# Klasifikasi Minat UKM Universitas Halu Oleo

## Deskripsi Proyek
Proyek ini bertujuan membangun sistem rekomendasi bidang minat Unit Kegiatan Mahasiswa (UKM) bagi mahasiswa Universitas Halu Oleo (UHO).

Sistem menggabungkan metode Machine Learning dan kecerdasan buatan berbasis aturan untuk membantu mahasiswa mengenali bidang kegiatan yang sesuai dengan minat mereka.

## Tujuan Proyek
1. Mengklasifikasikan bidang minat mahasiswa.
2. Membandingkan algoritma Naive Bayes dan Decision Tree.
3. Mengintegrasikan model dengan Forward Chaining dan Certainty Factor.
4. Menghasilkan rekomendasi bidang kegiatan beserta penjelasan pendukung.

## Metode yang Digunakan
- Naive Bayes
- Decision Tree
- Forward Chaining
- Certainty Factor

## Data Penelitian
- Jumlah responden: 99 mahasiswa.
- Jumlah kategori bidang minat: 7 kategori.
- Pengumpulan data: 4–12 Desember 2026.
- Data identitas langsung responden dihapus sebelum analisis.

## Hasil Evaluasi

| Model | Akurasi Uji | F1 Makro |
|---|---:|---:|
| Naive Bayes | 40% | 0,28 |
| Decision Tree | 36% | 0,28 |

Decision Tree dipilih berdasarkan hasil validasi silang yang lebih baik. Namun, performa model masih rendah sehingga sistem masih berupa purwarupa.

## Teknologi
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Gradio

## Cara Menjalankan Program
1. Buka notebook proyek menggunakan Google Colab.
2. Siapkan dataset CSV yang diperlukan.
3. Pastikan dataset sudah dianonimkan.
4. Jalankan kode secara berurutan.
5. Amati hasil klasifikasi dan rekomendasi.

Catatan: Dataset mentah tidak disertakan dalam repository publik untuk menjaga privasi responden.

## Kesimpulan
Proyek ini menghasilkan purwarupa sistem rekomendasi bidang minat UKM mahasiswa UHO dengan menggabungkan metode Machine Learning dan sistem berbasis aturan.

Hasil rekomendasi merupakan saran pendukung, bukan keputusan mutlak.

## Pengembang
**Andi Maiva Ismar**

Program Studi Teknik Informatika  
Fakultas Teknik  
Universitas Halu Oleo

## Kata Kunci
Kecerdasan Buatan, Naive Bayes, Decision Tree, Forward Chaining, Certainty Factor, UKM.
