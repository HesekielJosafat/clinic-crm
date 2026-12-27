```markdown
--- START OF FILE PRD.md ---

# PRD: ClinicPortal CRM
Versi 1.0 | Target: Portofolio Magang Laravel (Envolutions)

## 1. Masalah
Banyak klinik masih mengelola jadwal pasien secara manual (rentan bentrok jam praktik, antrean tidak transparan) dan tidak memiliki catatan riwayat interaksi (*follow-up*) untuk menjaga hubungan baik dengan pasien.

## 2. Solusi
Aplikasi web **Customer Portal & Mini CRM** berbasis Laravel dan PostgreSQL dengan fitur *booking* anti-bentrok, papan antrean *real-time*, integrasi data kualitas udara & hari libur asli, serta REST API siap pakai.

## 3. Pengguna
| Peran | Kebutuhan utama |
|---|---|
| `admin` | Mengelola layanan, jadwal dokter, status antrean live, tag pasien, dan catatan CRM. |
| `doctor` | Melihat daftar pasien hari ini dan menambahkan catatan medis/CRM pasca-konsultasi. |
| `patient` | Melihat info kualitas udara hari ini, booking jadwal tanpa bentrok, dan pantau antrean live. |

## 4. Fitur inti (MVP)
| Kode | Fitur | Selesai jika |
|---|---|---|
| F1 | Multi-Role Auth | Admin, Doctor, dan Patient bisa login dan diarahkan sesuai aksesnya; pasien lain tidak bisa intip data pasien lain (403). |
| F2 | Smart Booking Engine | Pasien bisa booking layanan & dokter; sistem otomatis menolak jika bentrok jadwal atau jatuh pada Hari Libur Nasional (API Nager.Date). |
| F3 | Live Queue & Info Udara | Dashboard pasien menampilkan kualitas udara live (Open-Meteo); ubah status antrean oleh Admin langsung muncul di browser tanpa refresh (Reverb). |
| F4 | Mini CRM & Tagging | Admin/Dokter bisa mencari/filter pasien, menempelkan banyak tag (`sync`), dan mencatat log `crm_logs` (*follow-up*). |
| F5 | REST API `/api/v1` | Endpoint booking dan jadwal dokter bisa diakses dengan token Sanctum dan mengembalikan format API Resource yang rapi. |

## 5. Daftar halaman
| Halaman | URL | Siapa yang boleh |
|---|---|---|
| Beranda & Antrean Live | `/` | Semua (publik untuk papan antrean) |
| Login / Register | `/login`, `/register` | Tamu |
| Patient Portal | `/dashboard`, `/appointments` | `patient` |
| CRM & Queue Management | `/admin/patients`, `/admin/appointments`, `/admin/services` | `admin`, `doctor` |

## 6. Di luar cakupan (Out of Scope)
- Aplikasi mobile native (Android/iOS).
- Payment gateway uang asli.
- Upload dokumen PDF/gambar rekam medis berukuran besar.

## 7. Ukuran keberhasilan
- Seluruh Feature Test (`php artisan test`) lolos 100% hijau.
- Endpoint API diuji di Postman dan berjalan sesuai HTTP status code.
- Kode lolos formatting `./vendor/bin/pint` dan terdokumentasi rapi dalam bahasa Inggris di GitHub.