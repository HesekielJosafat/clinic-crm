--- START OF FILE ARCHITECTURE.md ---

# ARCHITECTURE
Alur dan aturan tiap komponen ada di `BACKEND.md`.

## 1. Stack
| Lapisan | Teknologi |
|---|---|
| Framework | Laravel 11/12 (PHP 8.2+) |
| Tampilan | Blade + Tailwind CSS + Vite (Laravel Breeze) |
| API | REST API + Laravel Sanctum |
| Database | PostgreSQL |
| Cache / Queue | Laravel File/Database Cache & Queue (`database` driver) |
| Auth | Session (Web) & Sanctum Token (API) |
| Realtime | Laravel Reverb + Laravel Echo (Internal) & Open-Meteo / Nager.Date (Eksternal) |
| Lingkungan | Lokal (Laragon / Herd / XAMPP + PostgreSQL) |

## 2. Struktur folder
clinic-crm/
├── app/
│ ├── Enums/ # UserRole, AppointmentStatus, CrmLogCategory
│ ├── Events/ # Broadcast event (Laravel Reverb)
│ ├── Http/
│ │ ├── Controllers/{Web,Api/V1}
│ │ ├── Middleware/
│ │ ├── Requests/
│ │ └── Resources/
│ ├── Models/
│ ├── Policies/
│ └── Services/ # BookingService, HealthWeatherService
├── database/{migrations,seeders,factories}
├── docs/ # File .md perencanaan proyek
├── resources/{views,css,js}
├── routes/{web.php,api.php,channels.php}
└── tests/Feature/

## 3. Tabel database (7 Tabel Inti)
*(Kolom bertipe pilihan memakai `string` di migration dan di-cast ke PHP Enum di Model)*

| Tabel | Kolom penting | Relasi |
|---|---|---|
| `users` | id, name, email, password, phone, role (`string`), city_name | hasOne Doctor, hasMany Appointment, belongsToMany Tag |
| `doctors` | id, user_id, specialization, license_number, is_active | belongsTo User, hasMany DoctorSchedule & Appointment |
| `doctor_schedules` | id, doctor_id, day_of_week, start_time, end_time, quota_per_day | belongsTo Doctor |
| `services` | id, name, description, duration_minutes, price, is_active | hasMany Appointment |
| `appointments` | id, patient_id, doctor_id, service_id, appointment_date, start_time, queue_number, status (`string`), complaint_notes | belongsTo User (patient), Doctor, Service |
| `crm_logs` | id, patient_id, staff_id, appointment_id (nullable), category (`string`), notes, next_follow_up_date | belongsTo User (patient & staff), Appointment |
| `tags` & `patient_tag` | `tags`: id, name, color; `patient_tag`: user_id, tag_id | belongsToMany User |

## 4. Fase Pengerjaan
| Fase | Isi | Selesai jika |
|---|---|---|
| 1. Fondasi & Data | Breeze Auth, Role Middleware, Enums, 7 Migration, Model & Seeder | login multi-role jalan & seeder sukses di PostgreSQL |
| 2. Fitur Inti & CRM | Booking anti-bentrok, API Hari Libur, Dashboard CRM & Tagging | booking menolak bentrok/hari libur; CRM search & tag jalan |
| 3. API & Real-Time | REST API `/api/v1` (Sanctum), Open-Meteo Cache, Reverb Live Queue | API lolos di Postman & status antrean update tanpa refresh |
| 4. Tes & Siap Magang | Feature Tests, Policy, Security Review, README English & PDF GitHub | semua `php artisan test` hijau & Pint bersih |

## 5. Perintah Utama
```bash
php artisan serve
npm run dev
php artisan reverb:start
php artisan migrate:fresh --seed
php artisan test
./vendor/bin/pint
composer audit