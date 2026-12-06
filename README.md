# TAHFIZKU — SMP IT AD DURRAH

Landing page publik untuk memperkenalkan Sistem Manajemen Program Tahfizul Qur'an TAHFIZKU, menyediakan akses ke Web App, petunjuk akun Demo Viewer, dan unduhan APK Android.

## Isi repository

- `index.html` — halaman pengenalan aplikasi, daftar fitur, alur sistem, instruksi akun demo, FAQ, dan tautan unduhan.
- `style.css` — gaya responsif untuk desktop, tablet, dan ponsel Android.
- `config.js` — konfigurasi URL Web App, GitHub Pages, repositori, dan APK.
- `og-preview.png` — gambar pratinjau untuk berbagi tautan.
- `app-icon.png`, `favicon.png` — ikon aplikasi.
- `TAHFIZKU-SMPIT-AD-DURRAH.apk` — APK Android yang disediakan pengembang.

## Publikasi GitHub Pages

1. Buka repository `https://github.com/septianbinsaif/TAHFIZKU/`.
2. Unggah seluruh isi folder ini ke root repository, bukan folder pembungkusnya.
3. Pilih **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/(root)`, lalu klik **Save**.
6. Setelah proses publikasi selesai, situs diarahkan ke `https://septianbinsaif.github.io/TAHFIZKU/`.

Pastikan `config.js` memuat URL Web App aktif. Jangan mengunggah database, `Code.gs` backend, token, API key, atau data siswa ke repository publik.

## Akun Demo Viewer

Halaman publik menampilkan kredensial akun demonstrasi:

- Username: `Demo`
- Password: `Demo123`

Akun demo merupakan akun bersama untuk calon mitra. Hak aksesnya hanya Viewer: pengguna dapat menjelajahi menu, membuka pratinjau/simulasi, atau membaca penjelasan fungsi tombol. Akun demo tidak boleh digunakan untuk input data, perubahan, penghapusan, validasi, penerbitan akses orang tua, atau tindakan operasional.

Kredensial demo ditampilkan pada halaman publik dan dapat dilihat siapa pun. Jangan memasukkan informasi pribadi atau data siswa ke akun bersama ini. Data pada pratinjau demo merupakan data simulasi.

## Fitur yang dijelaskan

- Manajemen pengguna, kelas, siswa, pembagian siswa binaan, dan role.
- Buka Kelas dan pencatatan Identitas Kegiatan.
- Setoran Tambahan dan Muroja'ah dengan kualitas L, SL, CL, dan KL.
- Laporan Harian Tahfiz setelah kelengkapan catatan dan validasi guru terpenuhi.
- Monitoring progres sesuai role, divisi, kelas, serta siswa.
- Penilaian enam indikator Adab Al-Qur'an & Guru, skala 1–4.
- Portal Orang Tua dengan link/QR individual dan PIN terpisah.
- Ekspor daftar Portal Orang Tua ke PDF tanpa PIN.
- Rapor Tahfiz/Iqro', QR validasi rapor, dan Tanya AI.

## Informasi APK

- Nama: TAHFIZKU — SMP IT AD DURRAH
- Package ID: `id.addurrah.tahfizku`
- Version name: `1.0`
- Version code: `1`
- Minimum Android: 7.0 (API 24)
- Target SDK: 36
- Ukuran berkas: sekitar 16 MB

Pembaruan tampilan Web App dan fitur mengikuti deployment Apps Script. APK ini adalah pembungkus Android WebView dan tidak otomatis berubah nomor versinya ketika Web App diperbarui.

## Pengembang

Septian Syahputra, A.Md.Kom.

SMP IT AD DURRAH — Program Tahfizul Qur'an.
