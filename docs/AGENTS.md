--- START OF FILE AGENTS.md ---

# AGENTS.md: Aturan untuk AI

## Proyek
ClinicPortal CRM: aplikasi web Customer Portal dan Mini CRM untuk klinik kesehatan, dilengkapi fitur booking anti-bentrok, info kualitas udara real-time, dan antrean live. Detailnya ada di `PRD.md`.
Hanya web, tidak ada aplikasi mobile.

## Dokumen lain (baca saat relevan)
| File | Baca ketika |
|---|---|
| `PRD.md` | menentukan fitur, role, dan cakupan |
| `ARCHITECTURE.md` | membuat halaman, endpoint, atau tabel |
| `BACKEND.md` | menyentuh API, cache, auth, queue, realtime, atau keamanan |
| `TODO.md` | memulai dan menutup sesi |
| `workflow.md` | sebelum mulai mengerjakan apa pun |
| `SKILL.md` | diminta memakai pola prompt tertentu |

## Stack
Laravel 11/12 (Blade + REST API), PostgreSQL, Laravel Sanctum, Laravel Reverb, Laravel Cache & Queue (`database`), Tailwind CSS + Vite.
Cek versi di `composer.json` dan `package.json`, jangan menebak.

## Aturan kode
- Ikuti gaya dan struktur Laravel standar. Semua nama variabel, class, tabel, route, UI, dan commit message pakai **bahasa Inggris**.
- Halaman di `routes/web.php`, API di `routes/api.php` (prefix `/api/v1`).
- Controller tipis; validasi wajib pakai Form Request; logika bisnis rumit di `app/Services`.
- Database menggunakan PostgreSQL, tetapi tulis query Eloquent/SQL standar agar tetap portabel ke MySQL (hindari sintaks khusus seperti `ILIKE`, gunakan `LOWER()` untuk pencarian teks, dan gunakan kolom `string` + PHP Enum di `app/Enums/` alih-alih `$table->enum()`).
- Form Blade memakai `@csrf`. Tampilkan data dengan `{{ }}`. Dilarang query database di dalam file Blade.
- Hak akses memakai middleware (`role`) dan Laravel Policy.
- Hindari query N+1 (wajib `with()`). Perubahan skema database selalu lewat file migration baru.
- Kerjakan komponen sesuai fase di `TODO.md`, jangan loncat.

## Jangan pernah
- Menulis password, token, atau API key di kode, atau commit `.env`.
- Menambah library/package atau refactor di luar tugas tanpa bertanya.
- Mengaku kode sudah dites padahal belum menjalankan `php artisan test`.

## Gaya komunikasi
Pemilik proyek adalah mahasiswa yang sedang belajar Laravel dan mempersiapkan wawancara live code. Jelaskan keputusan penting dan alasan kode dengan bahasa Indonesia yang sederhana.