# Kucing Meluncur

Game belajar matematika kelas 1 sampai 9 dari Ofilabs Edu. Luncur ke gerbang yang jawabannya benar!

Main: https://riyadiambis.github.io/game-kucing-meluncur/

- Satu halaman HTML tanpa proses build. Ubah `index.html`, simpan ke cabang `main`, dan versi barunya langsung tayang.
- `ofi-game.js` berisi layar pembuka, pilihan kelas, bank soal kelas 1 sampai 9, dan pengiriman skor ke Ofilabs. Isinya sama di semua game Ofilabs, jadi kalau diubah, salin juga ke game lain.
- Tambahkan `?kelas=5` di alamat untuk langsung memilih kelas.
- Skor dikirim ke halaman Ofilabs lewat `postMessage`: `{ sumber: 'ofi-game', jenis: 'selesai', benar, total, detik }`. Tidak ada data pribadi yang dikirim.
