# Leaderboard Berlian Host
Buka index.html untuk preview lokal, tanpa instalasi. Podium menampilkan juara 1–3; daftar bawah menampilkan peringkat 4–10.

## Publish
Ekstrak ZIP. Upload isi folder ke root repository GitHub (index.html harus di root, bukan di dalam ZIP). Commit ke main. Di Settings → Pages pilih Deploy from a branch → main → / (root) → Save. Buka alamat yang muncul setelah deployment selesai.

## Update dari GitHub
Upload foto ke folder foto/, lalu edit data.js. Ganti nama, berlian, dan foto (contoh: "foto/nadia.jpg"). Angka ditulis tanpa titik pemisah ribuan. Foto kosong atau gagal dimuat akan menampilkan inisial. Nama file peka huruf besar/kecil. Tambah/hapus objek host sesuai kebutuhan; antarobjek dipisahkan koma. Isi periode dan waktu diperbarui secara manual. Commit perubahan, tunggu deployment selesai, lalu refresh halaman. Untuk periode baru, ganti label dan skor. Skor sama diurutkan menurut abjad nama. Tidak ada backend, data pribadi tersembunyi, atau sinkronisasi dengan aplikasi live: publikasikan hanya data yang boleh dilihat pengunjung.
