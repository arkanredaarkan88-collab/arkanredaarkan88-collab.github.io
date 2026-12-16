# Paket APK Lengkap Arkan Konter v6 + Asisten AI Offline

## Isi Paket ZIP
1. `index.html` — Aplikasi kasir offline Arkan Konter v6 dengan UI *Liquid Glass* 5-Tab (**Beranda**, **Kasir**, **Asisten AI**, **Kasbon**, **Laporan**), database **IndexedDB** murni tanpa CDN eksternal, khusus Top-Up E-Wallet & Token (tanpa menu tarik tunai), tarif admin otomatis berjenjang, tombol pintas `+000`, dan banner jadwal kulakan **Selasa & Jumat**.
2. `manifest.json` — Konfigurasi PWA layar penuh (`standalone`, mode portrait) untuk dibungkus menjadi Android APK.
3. `sw.js` — *Service Worker* agar aplikasi tetap berjalan 100% offline tanpa kuota internet.
4. `icon-192.png` & `icon-512.png` — Ikon aplikasi Android resolusi tinggi (*maskable*).
5. `.well-known/assetlinks.json` — File verifikasi TWA agar bilah alamat Chrome hilang total saat dibuka sebagai APK di HP.

## Cara Build APK dari HP (Tanpa Laptop)
1. Ekstrak seluruh isi file ZIP ini dan upload ke repository GitHub Pages kamu (`arkanredaarkan88-collab.github.io`).
2. Buka link GitHub Pages di browser HP, lalu buka **PWABuilder.com** -> masukkan URL GitHub Pages kamu -> pilih **Package for Stores** -> **Android** -> unduh hasil APK.
3. Salin kode **SHA-256 Fingerprint** dari halaman PWABuilder ke dalam file `.well-known/assetlinks.json`, lalu commit ulang ke GitHub agar mode layar penuh tanpa URL bar aktif.
