SEVENTBEST PWA - PAKET UJI COBA TERKONFIGURASI

URL Apps Script sudah dimasukkan ke config.js:
https://script.google.com/macros/s/AKfycbxCD_62ro3jqJCAjLa2mC_MEm1v7ltt2qr49pNArOIpB7u6vv2NrqU7x2PHDsL-CZb5/exec

ARSITEKTUR
- PWA ini adalah shell/launcher yang di-host pada HTTPS.
- Aplikasi utama tetap berjalan dari Google Apps Script di dalam tampilan aplikasi.
- Google Sheets, login, hak akses jabatan, pembatasan Site, dan transaksi tetap berada di sistem lama.
- PWA tidak menyimpan token, data pelanggan, pembayaran, atau transaksi secara offline. Koneksi internet wajib.

CARA UJI
1. Unggah seluruh ISI folder SeventBest_PWA ke hosting HTTPS (root situs).
2. Buka URL hosting tersebut melalui Chrome Android.
3. Pastikan halaman login SeventBest muncul dan lakukan uji login.
4. Coba menu sesuai hak akses, buka data pelanggan, lalu uji pencatatan pembayaran.
5. Jika semuanya berjalan, menu Chrome (tiga titik) > Install app / Tambahkan ke layar utama.

PENTING
- File ini belum di-host; Anda masih perlu menyediakan hosting HTTPS.
- URL Apps Script tidak dapat dibuka/diuji dari lingkungan pembuatan paket ini.
- Script Code.gs acuan yang pernah dikirim memiliki doGet() dengan setXFrameOptionsMode(ALLOWALL), yang dimaksudkan untuk mengizinkan iframe. Namun, browser/kebijakan Google dan autentikasi lintas situs tetap harus diuji langsung.
- Jika iframe menampilkan pesan refused to connect, atau login/google.script.run tidak berfungsi, jangan gunakan paket wrapper ini untuk produksi. Kita perlu beralih ke arsitektur PWA frontend yang terhubung ke backend melalui API yang sesuai atau membungkus web app secara berbeda.
- Tombol “Buka langsung” disediakan sebagai jalur uji cadangan ke URL Apps Script.
- Jangan jalankan setupSeventNet() atau migrasi untuk memasang PWA.

FILE
- index.html: launcher PWA.
- config.js: URL Apps Script sudah dikonfigurasi.
- manifest.webmanifest: identitas PWA.
- sw.js: cache shell statis saja.
- icons/: ikon aplikasi.
- Index_AppsScript_Acuan.html: salinan HTML sumber, untuk arsip/referensi saja.
