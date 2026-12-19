# Bubbleapps_Z

Bubbleapps modified by ZMR.

## Baru di 0.4z

- Buka multiple jendela untuk aplikasi yang sama (multi-instance)
- Toggle **Aplikasi ganda** di **Pengaturan > Atur jendela** & **Menu cepat** (default: Nyala; membuka lewat notifikasi tetap memulihkan jendela yang sudah ada)
- **Buka layar penuh** untuk aplikasi terkunci (App Lock / `FLAG_SECURE`): ketuk layar kosong saat gambar belum muncul (atau tombol **Layar penuh** di **Menu cepat**) untuk memindahkan tugas aktif ke layar utama (`display 0`). Tahan layar kosong untuk tetap menyalin laporan bug.
- **Animasi layar penuh → melayang**: transisi menyusut halus (`420ms`, `EMPHASIZED`) dari layar penuh ke posisi jendela mengambang (bisa diatur lewat toggle **Animasi layar penuh → melayang** di **Pengaturan > Atur jendela**, default: Nyala)
- **Fallback otomatis flag VirtualDisplay** (4 tingkat di `ZmrServer`): otomatis mencoba turun flag saat menghadapi batasan `FLAG_SECURE`, `DEVICE_DISPLAY_GROUP`, atau regresi Android 15 QPR2+ (`ADD_TRUSTED_DISPLAY`)
- Tema: Material, iOS gelap/terang, kaca cair, AMOLED, Senja, Hutan, plus aksen, kebulatan, transparansi kartu dan bentuk ikon
- Animasi dan detail di seluruh antarmuka (bisa dimatikan)
- Gestur gelembung: ketuk 2x atau seret untuk membuka, tahan lalu geser untuk pindah
- Pemilih aplikasi gaya sidebar dengan ikon sematan
- Atur ukuran, posisi dan hitbox gelembung menu, pemilih aplikasi dan sidebar
- Tata jendela: kiri, kanan, atas, bawah, penuh, tata semua
- Klik tembus dan menu cepat (tahan gelembung menu)
- Tile Quick Settings untuk gelembung menu
- Profil tampilan: Standar, Game, Hemat, Fokus, Saya
- Ingat ukuran, posisi dan transparansi tiap aplikasi

## Dihapus

- Kunci aplikasi

## Catatan

- Sebagian aplikasi yang secara paksa memakai `launchMode="singleInstance"` atau `singleTask` di sistem Android tetap bisa dibatasi oleh OS.
- Download versi terbaru di halaman [Releases](https://github.com/EkiraUtomo/Bubbleapps_Z/releases).
