# Peartz Bulk Uploader — Website GitHub Pages

Paket ini berisi website statis:
- `index.html` — halaman utama
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy
- `assets/style.css` — desain responsif

## Penting sebelum dipublikasikan
1. Ganti semua placeholder `[ADD A MONITORED ... EMAIL ...]` dengan email dukungan/privasi yang benar-benar dipantau.
2. Lengkapi bagian `[ADD GOVERNING LAW / JURISDICTION ...]` pada Terms setelah memastikan identitas operator dan hukum yang berlaku.
3. Tinjau seluruh isi dokumen dan pastikan cocok dengan perilaku aplikasi yang benar-benar akan dirilis.
4. Kebijakan ini mencerminkan prototipe saat ini: queue SQLite lokal, konfigurasi JSON lokal, dan kredensial API disimpan tanpa enkripsi oleh aplikasi. Jika kode diubah (misalnya menambah OAuth, telemetry, analytics, cloud sync, atau enkripsi), perbarui Privacy Policy.
5. Jangan menyebut situs ini sudah aktif atau sudah disetujui TikTok sampai benar-benar dipublikasikan dan diperiksa.

## Cara menerbitkan dengan GitHub Pages (gratis)
1. Login ke https://github.com
2. Klik **New repository**.
3. Beri nama, misalnya `peartz-bulk-uploader-site`.
4. Pilih **Public** (GitHub Free memerlukan repository public untuk Pages).
5. Buat repository.
6. Upload seluruh isi folder paket ini ke root repository. Pastikan `index.html` berada langsung di root, bukan di dalam folder tambahan.
7. Buka **Settings → Pages**.
8. Pada **Build and deployment**, pilih **Deploy from a branch**.
9. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
10. Tunggu proses deploy. GitHub akan menampilkan URL situs, biasanya:
   `https://USERNAME.github.io/peartz-bulk-uploader-site/`

## URL untuk TikTok Developer
Ganti `USERNAME` dengan username GitHub kamu dan sesuaikan nama repository:
- Website: `https://USERNAME.github.io/peartz-bulk-uploader-site/`
- Terms: `https://USERNAME.github.io/peartz-bulk-uploader-site/terms.html`
- Privacy: `https://USERNAME.github.io/peartz-bulk-uploader-site/privacy.html`

Buka ketiga URL di jendela browser privat untuk memastikan semuanya publik dan dapat diakses sebelum memasukkannya ke TikTok Developer.

## Catatan review TikTok
TikTok meminta website resmi yang informatif dan bukan sekadar landing/login page; tautan Terms dan Privacy harus terlihat serta aktif di website. URL Terms, Privacy, dan Web/Desktop juga dapat memerlukan verifikasi kepemilikan URL. Ikuti instruksi **URL properties** pada Developer Portal. Website ini membantu menyiapkan konten, tetapi tidak menjamin persetujuan aplikasi.
