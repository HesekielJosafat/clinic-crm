--- START OF FILE workflow.md ---

# workflow: Aturan Main

## Alur tiap sesi
1. Baca `TODO.md`, lalu pilih satu tugas dari fase yang aktif.
2. Kalau menyentuh lebih dari 2 file, tulis rencana singkat dan tunggu persetujuan.
3. Kerjakan sedikit demi sedikit di *feature branch* Git, lalu tes.
4. Perbarui `TODO.md` dan usulkan pesan commit dalam bahasa Inggris.

## Wajib minta izin
- Menghapus file atau folder
- Membuat atau mengubah file migration yang sudah di-commit
- Menambah atau mengganti package Composer / NPM
- Menjalankan `migrate:fresh` atau `db:wipe` (jika ada data penting)
- Menjalankan `git push --force`

## Boleh jalan sendiri
- Membuat/mengedit Controller, Service, Request, Resource, Enum, Policy, dan Blade sesuai tugas
- Memperbaiki bug yang jelas dan terbatas
- Menambah tes dan dokumentasi
- Menjalankan `php artisan test`, `./vendor/bin/pint`, dan `composer audit`

## Fitur dianggap selesai jika
- [ ] Kriteria di `PRD.md` terpenuhi
- [ ] `php artisan test` lolos
- [ ] Halaman dicoba di browser / endpoint dicoba di Postman
- [ ] Input salah (422), tanpa izin (403), dan data kosong ditangani
- [ ] `TODO.md` diperbarui

## Laporan
Ringkas: file yang diubah, alasannya, cara mengetes, dan poin penting yang perlu dipahami untuk persiapan *live code*.