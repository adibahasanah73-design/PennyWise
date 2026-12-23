# PennyWise V1 — Functional MVP

## Isi paket
- `index.html`: aplikasi utama.
- `manifest.json`: metadata instalasi PWA.
- `sw.js`: cache offline dasar.
- `icon-192.png` dan `icon-512.png`: ikon aplikasi menggunakan gambar yang kamu kirim.
- `icon.svg`: ikon vektor sumber.

## Fitur yang tersedia
- Satu saldo gabungan.
- Transaksi pemasukan/pengeluaran dengan kategori Personal atau Business.
- Beberapa target tabungan dengan foto pilihan dari galeri.
- Progress ring mengelilingi foto impian.
- Setoran tabungan mengurangi saldo tersedia dan tercatat sebagai transaksi.
- Tema terang/gelap.
- Ekspor/impor cadangan JSON.
- Data transaksi/target di localStorage; foto target di IndexedDB.

## Pasang dari HP Android tanpa PC (GitHub Pages)
1. Download dan ekstrak ZIP ini di HP. Pastikan semua file tetap berada dalam satu folder.
2. Buka `https://github.com` di Chrome Android dan masuk atau buat akun GitHub.
3. Buat repository baru bernama `pennywise`, pilih **Public**, lalu buat repository.
4. Di repository, pilih **Add file → Upload files**. Unggah semua isi folder `PennyWise_V1` (bukan folder luarnya): `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, dan `icon-512.png`.
5. Tekan **Commit changes**.
6. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch **main**, folder **/(root)**, lalu **Save**.
7. Tunggu proses penerbitan selesai. URL biasanya berbentuk `https://NAMA-USERNAME.github.io/pennywise/`. Gunakan URL yang ditampilkan pada halaman Pages.
8. Buka URL tersebut di Chrome Android. Dari menu ⋮ pilih **Install app** atau **Tambahkan ke layar utama**.

## Uji fungsi penting
1. Tambahkan pemasukan, misalnya Rp100.000.
2. Buat target tabungan, isi nama dan nominal, lalu pilih foto dari galeri.
3. Tambahkan setoran dari saldo yang tersedia. Periksa apakah progress ring bertambah dan saldo berkurang.
4. Tutup aplikasi lalu buka lagi. Periksa apakah target, foto, saldo, dan transaksi masih ada.
5. Setelah halaman berhasil dimuat sekali, aktifkan mode pesawat dan coba buka kembali. Perilaku offline perlu diuji di perangkat.
6. Dari menu Profile, ekspor cadangan JSON secara berkala.

## Catatan penting
Ini prototype PWA, bukan APK native dan bukan aplikasi perbankan. Tidak ada koneksi bank, login, sinkronisasi cloud, atau enkripsi khusus. Data disimpan di browser/perangkat; menghapus data situs atau penyimpanan browser dapat menghapus data aplikasi. Foto disimpan di IndexedDB. Jangan masukkan data keuangan sensitif sungguhan sebelum audit keamanan dan pengujian lebih lanjut.
