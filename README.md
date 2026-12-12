# 🎓 Aplikasi Pendaftaran Mahasiswa (CLI)

Aplikasi berbasis konsol (*Command Line Interface*) yang ditulis menggunakan bahasa pemrograman **Go (Golang)** untuk mengelola sistem pendaftaran mahasiswa baru di perguruan tinggi, lengkap dengan manajemen kuota jurusan, penentuan status kelulusan otomatis, pencarian data, serta pengurutan data.

**Nama Kelompok**
1. Jenny Salsabila - 103032500122 (IT 49-01)
2. Alisya Azzahra - 103032500106 (IT 49-01)

---

## ✨ Fitur Utama

### 1. Manajemen Jurusan
- **Tambah, Edit, & Hapus Jurusan:** Mengelola kode jurusan, nama jurusan, dan kapasitas kuota maksimal (maksimal 20 jurusan).
- **Monitoring Kuota Real-time:** Menampilkan jumlah pendaftar yang diterima beserta sisa kuota yang tersedia.
- **Data Awal Otomatis:** Sudah terisi 4 jurusan bawaan saat program dijalankan (`IT`, `RPL`, `IF`, dan `DS`).

### 2. Manajemen Mahasiswa & Seleksi Otomatis
- **Pendaftaran Mahasiswa Baru:** Menghasilkan nomor pendaftaran otomatis secara berurutan (`01`, `02`, dst.) dengan kapasitas maksimal 100 data mahasiswa.
- **Evaluasi Status Otomatis:**
  - **Diterima:** Nilai tes `>= 60` **dan** kuota jurusan masih tersedia.
  - **Ditolak:** Nilai tes `< 60` **atau** kuota jurusan sudah penuh.
  - **Pending:** Nilai tes dihapus/direset ke `0`.
- **Edit & Hapus Data/Nilai:** Mengubah biodata mahasiswa, memindahkan jurusan, serta memperbarui atau mereset nilai tes yang otomatis menyesuaikan status kelulusan.
- **Filter per Jurusan:** Menampilkan daftar mahasiswa yang dikelompokkan berdasarkan status (`Diterima`, `Ditolak`, dan `Pending`) pada jurusan tertentu.

### 3. Pengurutan Data (*Sorting*)
Menampilkan data mahasiswa secara *Ascending* (menaik) maupun *Descending* (menurun) berdasarkan:
- **Nilai Tes** menggunakan algoritma *Selection Sort*
- **Kode Jurusan** menggunakan algoritma *Selection Sort*
- **Nama Mahasiswa** menggunakan algoritma *Insertion Sort*

### 4. Pencarian Data (*Searching*)
Mencari detail data mahasiswa berdasarkan **Nomor Pendaftaran** menggunakan dua pilihan algoritma:
- **Sequential Search**
- **Binary Search**

---

## 🛠️ Teknologi & Struktur Data
- **Bahasa:** Go (Standard Library: `bufio`, `fmt`, `os`, `strconv`, `strings`)
- **Struktur Data:** *Static Array* (`TabJurusan[20]` dan `TabMahasiswa[100]`) dan `struct` (`Jurusan`, `Mahasiswa`).

---

## 🚀 Cara Menjalankan Program

1. **Pastikan Go sudah terinstal** di perangkat Anda:
   ```bash
   go version
