PRIVATE TERMINAL — tahap 1 (prototipe antarmuka)

Isi:
- index.html: UI terminal responsif
- manifest.webmanifest: metadata PWA
- sw.js: cache dasar agar shell aplikasi dapat dibuka kembali

Cara mencoba:
1. Ekstrak ZIP.
2. Unggah folder ke hosting statis yang memakai HTTPS (misalnya GitHub Pages atau hosting web Anda).
3. Buka URL dari Chrome Android.
4. Pilih menu browser > Tambahkan ke layar utama / Install app.

Kontrol prototipe:
- Ketik pesan lalu Enter untuk menambahkan satu entri dialog.
- Shift+Enter membuat baris baru di dalam satu pesan.
- Tombol MODE hanya untuk melihat warna HOST/GUEST pada prototipe.

PENTING:
Ini baru prototipe tampilan lokal. Pesan belum dikirim ke perangkat orang lain,
belum disimpan ke server, dan belum memiliki enkripsi end-to-end.
Tanda titik (·) pada contoh hanya penanda visual; belum membuktikan pengiriman.
Tahap berikutnya adalah membangun autentikasi dua perangkat, backend realtime,
serta enkripsi end-to-end sebelum dipakai untuk percakapan pribadi sungguhan.
