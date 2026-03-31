# 🧩 Algoritma Runut-Balik (Backtracking)

Kumpulan implementasi algoritma **Runut-Balik (Backtracking)** untuk menyelesaikan berbagai persoalan klasik matematika dan logika. Proyek ini dibuat sebagai bagian dari tugas mata kuliah Algoritma dan Pemrograman.

---

## 🚀 Fitur Utama

Proyek ini mencakup implementasi dari beberapa persoalan populer yang diselesaikan menggunakan pendekatan backtracking:

1.  **N-Queens (N-Ratu)**: Menempatkan $N$ ratu pada papan catur $N \times N$ tanpa saling menyerang.
2.  **Sum of Subset**: Mencari semua himpunan bagian dari kumpulan angka yang jumlahnya sama dengan target tertentu.
3.  **Maze Solving**: Menentukan lintasan keluar dari sebuah labirin (maze).
4.  **Graph Coloring (Pewarnaan Graf)**: Mewarnai simpul-simpul graf sehingga tidak ada dua simpul bertetangga dengan warna sama.
5.  **Skema Umum**: Template rekursif umum yang dapat diadaptasi untuk berbagai persoalan runut-balik.

---

## 📁 Struktur Proyek

| Nama File | Deskripsi |
| :--- | :--- |
| `runut_balik_umum.py` | Kerangka (template) umum algoritma backtracking versi rekursif. |
| `n_ratu.py` | Solusi untuk persoalan menempatkan Ratu di papan catur. |
| `sum_of_subset.py` | Mencari kombinasi angka yang menghasilkan jumlah tertentu. |
| `solve_maze.py` | Algoritma untuk mencari jalan keluar dalam labirin 2D. |
| `pewarnaan_graf.py` | Optimasi pewarnaan simpul graf dengan batasan warna minimum. |
| `app.py` | Entry point sederhana untuk pengujian sistem. |

---

## 🛠️ Cara Menjalankan

### Prasyarat
- **Python 3.x** terinstal di sistem Anda.

### Menjalankan Program
Anda dapat menjalankan masing-masing skrip secara mandiri lewat terminal/command prompt:

```bash
# Menjalankan persoalan Sum of Subset
python sum_of_subset.py

# Menjalankan persoalan N-Queens
python n_ratu.py

# Menjalankan Maze Solver
python solve_maze.py
```

Setiap program dilengkapi dengan antarmuka interaktif di terminal yang akan memandu Anda memasukkan parameter input (seperti jumlah angka, ukuran papan, atau target jumlah).

---

## 💡 Konsep Algoritma

**Backtracking** adalah algoritma berbasis rekursif yang mencoba membangun solusi secara bertahap. Jika sebuah langkah ternyata tidak mengarah ke solusi yang valid (melanggar batasan/pruning), algoritma akan "mundur" (backtrack) ke langkah sebelumnya dan mencoba kemungkinan lain.

**Pruning (Pemangkasan)**: Dalam proyek ini, fungsi pembatas (*bounding function*) diterapkan untuk menghentikan eksplorasi cabang pohon pencarian yang sudah pasti tidak akan menghasilkan solusi, sehingga meningkatkan efisiensi waktu eksekusi.

---

## 📝 Catatan Tugas
Dibuat berdasarkan materi slide perkuliahan mengenai **Algoritma Runut-Balik**. File ini mencakup verifikasi hasil (seperti pada `sum_of_subset.py` yang membandingkan hasil backtracking dengan brute force) untuk memastikan keakuratan logika.

---
*Dibuat dengan ❤️ untuk tugas Algoritma.*
