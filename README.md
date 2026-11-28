# CBT DTSL FT UGM

Aplikasi ujian berbasis komputer (Computer Based Test) untuk Departemen Teknik Sipil dan Lingkungan, Fakultas Teknik, Universitas Gadjah Mada.

Aplikasi ini berupa satu file `index.html` (frontend statis) dengan Supabase sebagai database dan penyimpanan gambar. Cocok di-hosting gratis di GitHub Pages.

## Fitur

- Peran **Dosen/Admin** dan **Mahasiswa** dengan login satu perangkat dan reset login.
- Lima jenis soal: pilihan ganda, pilihan ganda kompleks, menjodohkan, benar/salah, dan esai (koreksi manual).
- Impor soal dari Word (.docx) dengan gambar dan rumus, serta impor mahasiswa dari Excel.
- Pengacakan soal dan opsi, simpan jawaban otomatis, timer dan penilaian di sisi server.
- Deteksi pindah tab, monitoring ujian real-time, analisis butir soal.
- Dashboard infografis: kelulusan, distribusi nilai, rata-rata per kelas, capaian ujian, dan peringkat teratas.
- Reset password oleh dosen (password acak atau ditentukan) dan ubah password mandiri.
- Cetak kartu peserta dan daftar hadir.

## Struktur repo

| File | Keterangan |
|---|---|
| `index.html` | Seluruh aplikasi (isi konfigurasi Supabase di dalamnya) |
| `PANDUAN_INSTALASI.md` | Panduan lengkap dari awal sampai aplikasi berjalan |
| `.gitignore` | Mencegah `supabase_setup.sql` ikut ter-commit |

`supabase_setup.sql` sengaja tidak masuk repo. Lihat bagian keamanan di panduan.

## Mulai cepat

1. Buat project Supabase, lalu jalankan `supabase_setup.sql` di SQL Editor.
2. Isi `URL` dan `ANON_KEY` pada `SUPABASE_CONFIG` di `index.html`.
3. Unggah ke GitHub, aktifkan GitHub Pages.
4. Login dengan `admin` / `admin123`, lalu segera ganti password.

Langkah rinci ada di [PANDUAN_INSTALASI.md](PANDUAN_INSTALASI.md).
