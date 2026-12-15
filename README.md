# Arkan Konter PWA + Asisten AI Offline

Aplikasi kasir & pembukuan **Arkan Konter** versi pembaruan:
1. **Semua Transfer Potong Saldo Utama:** Mau kirim ke DANA, GoPay, OVO, ShopeePay, LinkAja, Listrik PLN, atau Bank, semuanya otomatis memotong **Saldo Utama (ShopeePay)** sehingga dompet lain tidak akan minus lagi.
2. **Pemisahan Modal Pokok & Untung Admin:** Saldo Utama hanya berkurang sebesar modal pokok transfer, sementara Tunai Laci atau Kasbon bertambah sebesar `Pokok + Admin`.
3. **Asisten AI Offline (Catat Cepat & Pengingat):**
   - Ketik atau tempel daftar transaksi sekaligus (contoh: `matnor dana 50k kasbon`, `radit gopay 100rb`, `tunai dana 140k admin 10k`).
   - Pengingat otomatis jadwal isi ulang **Selasa & Jumat**, prediksi kecukupan saldo, deteksi transaksi dobel, dan pembuat pesan tagihan WhatsApp kasbon sekali klik.
4. **100% Offline & Siap APK:** Tanpa CDN eksternal, mendukung penyimpanan ganda (`IndexedDB` + `LocalStorage`), backup JSON, dan siap di-build lewat PWABuilder.

## Cara Pasang di GitHub Pages & PWABuilder
1. Upload semua isi folder ZIP ini (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) ke repository GitHub Pages kamu (`arkanredaarkan88-collab.github.io`).
2. Buka link GitHub Pages di browser HP untuk memastikan tampilan sudah muncul dan berstatus **Offline Ready**.
3. Jika ingin dijadikan APK Android baru, masukkan link GitHub Pages ke **PWABuilder.com** lalu unduh paket Android APK-nya.
4. 
