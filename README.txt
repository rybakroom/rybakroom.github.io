PRIVATE TERMINAL — pembaruan posisi kursor

Perubahan:
- Baris input/kursor sekarang berada di dalam alur riwayat percakapan,
  tepat setelah pesan terakhir, bukan menempel di bagian bawah layar.
- Pesan baru disisipkan sebelum baris input sehingga kursor tetap menjadi
  baris terakhir.
- Area percakapan dapat di-scroll secara vertikal mengikuti posisi kursor.
- Tampilan HOST/GUEST dan Enter untuk mengirim tetap dipertahankan.

Ini masih prototipe UI lokal. Belum mengirim pesan antarperangkat,
belum memiliki penyimpanan server, autentikasi, atau enkripsi end-to-end.
