```markdown
--- START OF FILE BACKEND.md ---

# BACKEND: 7 Komponen Utama

```mermaid
flowchart LR
  B[Browser / Postman] --> R_WEB[routes/web.php]
  B --> R_API[routes/api.php /v1]
  R_WEB & R_API --> CTRL[Thin Controllers + FormRequest]
  CTRL --> SVC[app/Services]
  SVC --> DB[(PostgreSQL)]
  SVC --> CACHE[(Laravel Cache / Queue)]
  SVC --> EXT[Open-Meteo & Nager.Date API]
  SVC --> REV[[Laravel Reverb WebSocket]] --> B

1. API: REST
Prefix /api/v1, nama endpoint kata benda jamak (/appointments, /doctors).
Status code jujur: 200, 201, 401, 403, 404, 422, 429, 500.
Respons diformat lewat API Resource, daftar data wajib pakai paginate().
2. Database: PostgreSQL
Sumber data utama. Gunakan foreignId()->constrained() dan index pada kolom yang sering dicari (appointment_date, status).
Pencarian teks case-insensitive wajib pakai whereRaw('LOWER(col) LIKE ?', [...]) agar tetap kompatibel jika dijalankan di MySQL.
Kolom berstatus tetap menggunakan string di migration + PHP Enum di Model.
Gunakan DB::transaction() jika menyimpan beberapa tabel sekaligus, dan with() untuk mencegah N+1.
3. Cache & Queue (Bawaan Laravel)
Cache (Cache::remember): Menyimpan respons API eksternal (Open-Meteo 30 menit, Hari Libur Nasional 24 jam).
Queue (database driver): Pengiriman email notifikasi booking di latar belakang.
4. Auth & Authorization: Session, Sanctum, Policy
Web (Blade): Session + Cookie CSRF bawaan Laravel Breeze.
REST API: Laravel Sanctum (Bearer Token).
Hak Akses: Middleware role:admin,doctor + Policy agar pasien hanya bisa mengakses Appointment miliknya sendiri.
5. Realtime: Laravel Reverb & External Public APIs
Internal (Laravel Reverb): PostgreSQL tetap sumber data utama. Saat Admin/Dokter mengubah status antrean, Laravel memancarkan event AppointmentStatusUpdated (ShouldBroadcast) ke channel clinic-queue, dan browser memperbarui tampilan via Laravel Echo.
Eksternal (Data Asli):
https://air-quality-api.open-meteo.com/v1/air-quality (Kualitas udara real-time sekitar klinik).
https://date.nager.at/api/v3/PublicHolidays/{year}/ID (Cek hari libur resmi Indonesia).
6. Validasi & Clean Code
Validasi input wajib lewat FormRequest.
Logika kalkulasi antrean, cek bentrok jadwal, dan pemanggilan API eksternal wajib di app/Services/.
7. Quality & Security (OWASP Top 10:2025)
Password di-hash, rahasia di .env, validasi ketat di server, rate limit (throttle) pada login dan API.
Tulis Feature Test untuk skenario sukses, gagal validasi, dan akses terlarang (403).
Rutin jalankan ./vendor/bin/pint, php artisan test, dan composer audit.