--- START OF FILE SKILL.md ---

# SKILL: Kumpulan Prompt Berulang
Panggil dengan: "Pakai pola [nama] di SKILL.md untuk [file/fitur]."

## Rencana fitur
Pecah fitur ini jadi langkah kecil. Sebutkan route, tabel, Service/Policy di `BACKEND.md` yang terlibat, risiko, dan cara mengetes. Belum perlu menulis kode.

## Endpoint baru
Buat endpoint [nama] di `/api/v1` sesuai `BACKEND.md`: Form Request validasi, Policy, API Resource, status code jujur, dan feature test.

## Halaman baru
Buat halaman [nama] memakai layout Blade Breeze yang ada, dengan validasi, pesan error, dan tampilan saat data kosong.

## Tes
Buat feature test di `tests/Feature`. Cakup kasus sukses, input salah (422), tanpa izin (403), dan data kosong. Jalankan `php artisan test` dan laporkan hasilnya.

## Debugging
Error: [tempel pesan atau log]. Langkah mengulang: [isi].
Cari akar masalah dulu, jelaskan buktinya dengan bahasa sederhana, baru usulkan perbaikan terkecil.

## Security review (OWASP Top 10:2025)
Periksa satu per satu dan urutkan temuan dari yang paling berbahaya:
A01 Broken Access Control, A02 Security Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection, A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures, A09 Security Logging and Alerting Failures, A10 Mishandling of Exceptional Conditions.

## Refactor
Rapikan kode ini tanpa mengubah perilaku (misal memindahkan logika dari Controller ke Service). Jalankan `php artisan test` sebelum dan sesudah.

## Performa
Cari query N+1, index PostgreSQL yang kurang, data tanpa pagination, dan peluang `Cache::remember`. Tunjukkan perbedaannya sebelum dan sesudah.

## Simulasi Live Code (Persiapan Magang)
Beri saya 1 soal studi kasus Laravel (30–45 menit) terkait CRUD/Relasi/API/Debugging tanpa saya melihat proyek utama, lalu evaluasi hasil kode saya seperti pewawancara Envolutions.

## Tutup sesi
Perbarui `TODO.md`: yang selesai, yang belum, masalah, dan langkah berikutnya.