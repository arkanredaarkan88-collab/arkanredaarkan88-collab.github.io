# Paket APK Arkan Konter v6 (Tema Terang + 1-Tap Kembali Data Sebelumnya)

## Isi Paket ZIP
1. `index.html` — Aplikasi kasir offline Arkan Konter v6 tema terang (*Fintech Light UI*) dengan fitur **1-Tap Kembali Data Sebelumnya (`↩️ Undo`)** di header atas, notifikasi toast, Beranda, dan menu Laporan (menyimpan hingga 12 riwayat perubahan terakhir secara otomatis di IndexedDB & LocalStorage), 5-Tab (**Beranda**, **+ Top Up**, **AI Pintar**, **Kasbon**, **Laporan**), tanpa tarik tunai, tarif admin berjenjang, tombol `+000`, serta pengingat isi ulang **Selasa & Jumat**.
2. `manifest.json` — Konfigurasi PWA layar penuh (`standalone`, warna tema `#0B6BCB`) untuk dibungkus menjadi Android APK.
3. `sw.js` — *Service Worker* agar aplikasi berjalan 100% offline tanpa internet.
4. `icon-192.png` & `icon-512.png` — Ikon aplikasi Android tema terang.
5. `.well-known/assetlinks.json` — Verifikasi TWA agar bilah alamat Chrome hilang total saat dibuka sebagai APK.
