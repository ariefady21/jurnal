# Jurnal Trading Forex

Aplikasi web & PWA (Progressive Web App) interaktif untuk mencatat jurnal trading harian (Akun **Cent**, **USD**, dan **IDR**), manajemen risiko pip & lot otomatis, konversi kurs USD/IDR realtime, penasihat *money management*, serta sinkronisasi Cloud otomatis menggunakan Firebase Authentication & Cloud Firestore.

## Fitur Utama

- **Multi-Akun & Filter Periode**: Kelola beberapa akun trading sekaligus dengan filter Mingguan, Bulanan, Tahunan, dan Rentang Tanggal kustom.
- **Kalkulator Risiko & Lot Rekomendasi**: Menghitung nilai per-pip, target pips (termasuk spread & multi-layer), batas SL pips, serta rekomendasi lot dinamis sesuai pertumbuhan saldo.
- **Rekomendasi Money Management**: Analisis keamanan nominal deposit untuk akun Cent maupun IDR agar risiko tetap terjaga.
- **Sinkronisasi Cloud & Mode Offline (PWA)**: Dapat dipakai langsung di browser (`localStorage`), disinkronkan real-time ke Cloud Firestore lewat login Google, serta dapat diinstal di smartphone (Android & iOS) sebagai aplikasi mandiri.
- **Ekspor & Cadangan Data**: Ekspor tabel ke CSV (aman untuk Excel & Google Sheets) serta Backup/Restore JSON seluruh akun.

---

## Menjalankan Secara Lokal

1. Pastikan **Node.js 20+** (atau **Bun**) terpasang.
2. Instal dependensi:
   ```bash
   npm install
   ```
3. Salin `firebase-applet-config.example.json` menjadi `firebase-applet-config.json`, lalu isi dengan konfigurasi Web App dari proyek Firebase Anda sendiri.
4. Aktifkan **Authentication → Google Sign-In** dan **Cloud Firestore** pada Firebase Console.
5. Deploy aturan keamanan dari file `firestore.rules`:
   ```bash
   npx firebase deploy --only firestore:rules
   ```
6. Jalankan server pengembangan:
   ```bash
   npm run dev
   ```

---

## Deploy ke Netlify (Agar Login Google Berhasil)

Konfigurasi Netlify sudah disiapkan di `netlify.toml` (termasuk header `Cross-Origin-Opener-Policy: same-origin-allow-popups` untuk popup login Google dan *fallback* SPA). Agar **Masuk dengan Google** berjalan di domain Netlify Anda:

1. Buka **Firebase Console** proyek Anda (`intense-rock-8cbh2` atau proyek milik Anda sendiri) → **Authentication → Settings → Authorized domains**.
2. Klik **Add domain**, lalu masukkan domain Netlify Anda (misalnya `nama-aplikasi.netlify.app` dan custom domain jika ada).
3. Jika Anda mengaktifkan pembatasan *HTTP referrers* pada **Browser API Key** di **Google Cloud Console → Credentials**, tambahkan juga `https://nama-aplikasi.netlify.app/*`.

---

## Daftar Periksa Keamanan Sebelum Publikasi / Open-Source

1. **Jangan unggah kredensial pribadi server** — aplikasi ini 100% client-side + Firebase; tidak ada secret key server atau private API key di dalam kode.
2. **Konfigurasi Web Firebase (`firebase-applet-config.json`)** hanya berisi pengenal klien publik (bukan rahasia server). Tetap lakukan dua pengamanan berikut di Console proyek Anda:
   - **Firebase Console → Authentication → Settings → Authorized domains**: hanya cantumkan domain produksi resmi Anda dan `localhost` untuk pengembangan lokal; hapus domain uji yang tidak lagi dipakai.
   - **Google Cloud Console → Credentials → Browser API Key**: batasi **Application restrictions** ke *HTTP referrers* domain produksi Anda dan batasi **API restrictions** ke Firebase Auth & Firestore saja.
3. **Aturan Firestore (`firestore.rules`)** sudah memblokir seluruh akses anonim/email belum terverifikasi, memaksa isolasi per pengguna (`request.auth.uid == userId`), memvalidasi skema ketat tanpa field liar, dan memvalidasi panjang/batas angka setiap dokumen.

---

## Instalasi di Smartphone (PWA)

- **Android (Chrome / Edge / Samsung Internet)**: Buka aplikasi lalu ketuk tombol **Install App** di bilah atas atau menu browser → *Tambahkan ke layar utama / Install app*.
- **iPhone / iPad (Safari)**: Buka aplikasi di Safari, ketuk ikon **Bagikan (Share)** → **Tambahkan ke Layar Utama (Add to Home Screen)**.
