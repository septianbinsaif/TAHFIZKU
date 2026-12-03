# TAHFIZKU — SMP IT AD DURRAH

Landing page unduhan dan pengenalan aplikasi Android TAHFIZKU.

## Isi
- `index.html` — landing page dengan Open Graph metadata untuk preview WhatsApp.
- `og-preview.png` — gambar pratinjau 1200 × 630.
- `app-icon.png` dan `favicon.png` — ikon yang diekstrak dari APK.
- `TAHFIZKU-SMPIT-AD-DURRAH.apk` — file APK yang diberikan oleh pengembang.
- `config.js` — konfigurasi tombol buka website dan tautan repo.

## Konfigurasi sebelum publikasi
1. Buka `config.js`.
2. Isi `WEB_APP_URL` dengan URL Web App TAHFIZKU yang aktif dan berakhiran `/exec`.
3. Setelah membuat repo dengan nama `TAHFIZKU`, ubah `septianbinsaif` pada `config.js`.
4. Ganti `septianbinsaif` di metadata `canonical`, `og:url`, `og:image`, `og:image:secure_url`, dan `twitter:image` dalam `<head>` `index.html`.

## Publikasikan dengan GitHub Pages
1. Buat repository publik bernama `TAHFIZKU`.
2. Unggah seluruh isi folder ini ke root repository (bukan folder luarnya).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/ (root)`, kemudian Save.
6. Tunggu GitHub Pages selesai menerbitkan situs. URL normalnya:
   `https://septianbinsaif.github.io/TAHFIZKU/`

GitHub Pages menerbitkan file statis dari root atau folder `/docs` pada branch yang dipilih. Lihat dokumentasi GitHub Pages:
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Preview WhatsApp
WhatsApp membaca metadata Open Graph dari halaman yang dapat diakses publik. Metadata harus berisi URL final dan gambar yang dapat diakses tanpa login. `og:image` diatur ke `og-preview.png` ukuran 1200 × 630. Setelah publikasi, perbarui semua placeholder username sebelum membagikan tautan.

## Informasi APK yang dibaca dari berkas
- Nama aplikasi: TAHFIZKU — SMP IT AD DURRAH
- Package ID: `id.addurrah.tahfizku`
- Version name: `1.0`
- Version code: `1`
- Minimum Android SDK: `24` (Android 7.0)
- Target SDK: `36`
- APK: sekitar 16 MB

## Pengembang
Septian Syahputra, A.Md.Kom.

## Ringkasan aplikasi
TAHFIZKU adalah sistem manajemen Program Tahfizul Qur'an SMP IT AD DURRAH. Sistem mendukung data pengguna, guru, kelas, siswa, penugasan, pencatatan setoran tambahan dan muroja'ah, riwayat hafalan, monitoring, evaluasi, laporan bulanan, rapor Tahfiz/Iqro', serta QR validasi rapor. Penggunaan fitur mengikuti role dan penugasan akun.

## Catatan
- APK dalam paket ini disalin dari berkas yang disediakan pengembang; file APK tidak dimodifikasi.
- Tombol **Buka Website** baru aktif setelah `WEB_APP_URL` diisi.
- GitHub Pages bersifat publik. Jangan memasukkan data siswa, kredensial, API key, file database, atau source code backend sekolah ke repository ini.
- Halaman ini menjelaskan aplikasi dan menyediakan APK; halaman ini tidak memuat database atau data pengguna TAHFIZKU.


Seluruh berkas utama berada langsung di root repository; tidak ada folder `assets` atau `downloads`.


## URL yang telah dikonfigurasi
- Website: https://septianbinsaif.github.io/TAHFIZKU/
- Repository: https://github.com/septianbinsaif/TAHFIZKU/
- Web App TAHFIZKU: https://script.google.com/macros/s/AKfycbyrcfNXaTqWYxRc5HM5VGtaI_7TIoLdvGUieNuL_ZNUecUjzM6K-uKvLXsToKg5654N/exec


## URL yang telah dikonfigurasi
- Website: https://septianbinsaif.github.io/TAHFIZKU/
- Repository: https://github.com/septianbinsaif/TAHFIZKU/
- Web App TAHFIZKU: https://script.google.com/macros/s/AKfycbyrcfNXaTqWYxRc5HM5VGtaI_7TIoLdvGUieNuL_ZNUecUjzM6K-uKvLXsToKg5654N/exec
