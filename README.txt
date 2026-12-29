# Paket PWA SMAI — versi awal

Paket ini menyediakan dua pintasan PWA terpisah yang membuka aplikasi Apps Script yang sama.

## Isi
- `admin/` — SMAI Admin
- `guru/` — Portal Guru SMAI
- `index.html` — halaman awal untuk memilih aplikasi

## Alamat aplikasi yang digunakan
- Admin: https://script.google.com/macros/s/AKfycbww7uRiRbgsFCEIx_GYFLxdNZ0tBRFcDBqiM3xZQFed-_JKaXHFrrpGs6Xz7fMlQAr0/exec
- Portal Guru: https://script.google.com/macros/s/AKfycbww7uRiRbgsFCEIx_GYFLxdNZ0tBRFcDBqiM3xZQFed-_JKaXHFrrpGs6Xz7fMlQAr0/exec?guru=1

## Cara kerja dan batasan
- Paket ini **tidak mengubah Code.gs, Index.html, TampilanPortalGuru.html, database, backup, atau import** pada Apps Script.
- Kedua PWA membuka deployment Apps Script yang sama melalui iframe.
- Service worker hanya menyimpan berkas pembungkus PWA (HTML, manifest, ikon). Halaman Apps Script, login, data, dan proses server **tidak** disimpan offline.
- Karena itu koneksi internet tetap diperlukan untuk menggunakan aplikasi dan seluruh fitur server.
- Ikon saat ini hanya ikon sementara bertuliskan ADMIN/GURU. Ganti nanti dengan desain ikon pilihan Anda tanpa mengubah fungsi PWA.

## Publikasi
PWA harus di-host pada alamat HTTPS. Salah satu pilihan gratis adalah GitHub Pages:
1. Buat repository GitHub baru, misalnya `smai-pwa`.
2. Unggah seluruh isi folder paket ini (folder `admin`, `guru`, dan `index.html`) ke akar repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.
5. Setelah GitHub Pages aktif, buka alamat Pages tersebut:
   - `https://NAMA-USER.github.io/NAMA-REPOSITORY/admin/`
   - `https://NAMA-USER.github.io/NAMA-REPOSITORY/guru/`
6. Buka masing-masing alamat dari Chrome/Edge dan pilih **Install app** atau **Tambahkan ke layar utama** jika tersedia.

## Catatan pengujian
Sesudah dipublikasikan, uji login, menu, cetak, backup, import, dan komunikasi `google.script.run` pada kedua alamat. Jika browser menolak menampilkan aplikasi dalam iframe atau ada fitur yang memerlukan jendela utama, pembungkus perlu disesuaikan. Jangan mengubah deployment Apps Script sebelum pengujian ini dilakukan.
