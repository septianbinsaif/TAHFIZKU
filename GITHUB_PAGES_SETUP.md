# LANGKAH PUBLIKASI GITHUB — TAHFIZKU

1. Login ke GitHub menggunakan akun pemilik aplikasi.
2. Buat repository baru:
   - Repository name: `TAHFIZKU`
   - Visibility: Public
   - Initialize with README: boleh tidak dicentang (paket ini sudah menyediakan README).
3. Unggah **isi folder** paket `TAHFIZKU_GITHUB_SITE` ke root repository.
4. Pada repository, masuk ke **Settings → Pages**.
5. Di **Build and deployment**, pilih:
   - Source: Deploy from a branch
   - Branch: `main`
   - Folder: `/(root)`
6. Klik Save.
7. Setelah Pages aktif, alamat situs mengikuti format:
   `https://septianbinsaif.github.io/TAHFIZKU/`
8. Isi `WEB_APP_URL` pada `config.js` dengan URL Apps Script TAHFIZKU aktif.
9. Ganti placeholder `septianbinsaif` di metadata `<head>` index.html serta `config.js` dengan username GitHub Anda.
10. Commit perubahan, kemudian tunggu proses Pages selesai.
11. Uji link website dan link download APK.
12. Kirim URL GitHub Pages ke WhatsApp. Preview menggunakan `og:title`, `og:description`, `og:image`, dan `og:url`.

Catatan penting:
- GitHub Pages menerbitkan berkas statis; `index.html` menjadi halaman utama.
- Repository publik berarti APK dan seluruh file di repo dapat diunduh publik.
- Jangan unggah file database, kredensial, API Key, atau source Code.gs sekolah.
- Jika preview WhatsApp belum berubah setelah revisi metadata, bisa jadi WhatsApp masih memakai cache preview sebelumnya.


## Alamat publik yang disiapkan
- Repository: https://github.com/septianbinsaif/TAHFIZKU/
- GitHub Pages: https://septianbinsaif.github.io/TAHFIZKU/
- Tombol Buka Website menuju: https://script.google.com/macros/s/AKfycbyrcfNXaTqWYxRc5HM5VGtaI_7TIoLdvGUieNuL_ZNUecUjzM6K-uKvLXsToKg5654N/exec


## Alamat publik yang disiapkan
- Repository: https://github.com/septianbinsaif/TAHFIZKU/
- GitHub Pages: https://septianbinsaif.github.io/TAHFIZKU/
- Tombol Buka Website menuju: https://script.google.com/macros/s/AKfycbyrcfNXaTqWYxRc5HM5VGtaI_7TIoLdvGUieNuL_ZNUecUjzM6K-uKvLXsToKg5654N/exec
