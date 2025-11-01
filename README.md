# ☁️ Mini Cloud Drive Aza

Proyek ini merupakan tugas **Case Study Mata Kuliah Cloud Computing dan Security** dengan tema  
**“Perancangan dan Implementasi Sistem Aman Berbasis Cloud”**.

## 🧩 Deskripsi Singkat
Aplikasi sederhana berbasis web yang memungkinkan pengguna untuk:
- Mengunggah (upload) file ke penyimpanan cloud.
- Melihat dan mengunduh (download) file langsung dari cloud.

Data disimpan menggunakan **Supabase Storage (Free Tier)** sehingga seluruh file tersimpan aman di cloud tanpa perlu server berbayar.

## 🧠 Tujuan Proyek
- Memahami cara kerja sistem penyimpanan cloud (Storage as a Service).
- Menerapkan mekanisme keamanan dasar dalam cloud seperti autentikasi, akses publik terbatas, dan enkripsi SSL.
- Melakukan deployment aplikasi sederhana berbasis cloud secara gratis.

## ⚙️ Teknologi yang Digunakan
| Komponen | Platform / Tools |
|-----------|------------------|
| **Cloud Platform** | [Supabase Storage](https://supabase.com) |
| **Frontend** | HTML + JavaScript |
| **Hosting (Opsional)** | Netlify / Vercel (Free Tier) |
| **Keamanan** | SSL bawaan Supabase, Key Authentication |

## 📄 File dalam Proyek
| File | Deskripsi |
|------|------------|
| `cloud-drive.html` | Halaman utama — Upload & View file dari cloud |
| `index.html` | Versi upload sederhana |
| `view-files.html` | Versi tampilan daftar file sederhana |
| `README.md` | Dokumentasi proyek |

## 🚀 Cara Menjalankan
1. Buka file `cloud-drive.html` di browser.  
2. Masukkan file yang ingin diunggah.  
3. Klik tombol **Upload** untuk mengirim file ke cloud.  
4. Klik **Tampilkan File** untuk melihat dan mengunduh file yang tersimpan.  

> Pastikan `SUPABASE_URL` dan `SUPABASE_ANON_KEY` telah diisi dengan data dari akun Supabase kamu.

## 🔒 Mekanisme Keamanan
- **Anon Public Key** digunakan hanya untuk akses Storage publik.  
- Akses file dibatasi sesuai bucket (`user-files`).  
- SSL aktif otomatis melalui domain Supabase (`https://...supabase.co`).  
- Sistem mendukung penghapusan file manual lewat dashboard Supabase.

## 📊 Hasil Implementasi
Proyek ini berhasil mengimplementasikan sistem penyimpanan berbasis cloud dengan keamanan dasar menggunakan Supabase.  
Aplikasi dapat digunakan untuk upload, view, dan download file secara langsung dengan enkripsi koneksi HTTPS.

## 👩‍💻 Pengembang
**Nama:** Azra Maryam  
**NIM:** 230170098  
**Program Studi:** Teknik Informatika  
**Universitas:** Universitas Malikussaleh  
**Tahun:** 2025

---