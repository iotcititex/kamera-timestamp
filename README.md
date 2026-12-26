# Kamera Timestamp

Aplikasi web ringan (PWA) untuk Android dan iPhone. Tombol merah membuka **kamera bawaan HP**, lalu
tanggal, jam, zona waktu (WIB/WITA/WIT), nama operator, catatan, koordinat GPS dengan peta mini
bertitik lokasi, dan sampai 2 logo ditempelkan ke foto.
Tanpa framework, dan foto tidak diunggah ke mana pun.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (tampilan + logika stempel) |
| `manifest.json` | Supaya bisa dipasang di layar utama seperti aplikasi |
| `sw.js` | Menyimpan aplikasi di HP supaya tetap jalan tanpa internet |
| `icons/` | Ikon aplikasi |

## Cara memasang di HP

Aplikasi harus dibuka lewat **HTTPS** supaya GPS, mode offline, dan pemasangan berfungsi.
Unggah isi folder ini ke hosting statis gratis, misalnya:

- **GitHub Pages**: buat repositori, unggah semua file, lalu aktifkan Settings → Pages.
- **Netlify** atau **Cloudflare Pages**: seret folder ini ke halaman deploy mereka.

Setelah itu buka alamatnya di HP:

- **Android (Chrome)**: menu ⋮ → *Instal aplikasi* / *Tambahkan ke layar utama*.
- **iPhone (Safari)**: tombol Bagikan → *Tambah ke Layar Utama*.

## Cara pakai

1. Tekan tombol merah → kamera bawaan HP terbuka → ambil foto.
2. Foto langsung diberi stempel. Tekan **Simpan**:
   - Android: tersimpan di folder *Download* (muncul di Galeri).
   - iPhone: muncul lembar bagikan → pilih *Simpan Gambar* (masuk ke Foto).
3. Tombol **Galeri** untuk memberi stempel pada foto lama; waktunya diambil dari data asli foto (EXIF).
4. **Operator**: tambahkan nama sekali di pengaturan, nama tersimpan otomatis. Setelah itu nama-nama
   muncul di baris di atas tombol kamera; ketuk untuk mengganti operator, ketuk lagi untuk melepas.
   Stempel menulis `Operator: <nama>`.
5. **Titik peta**: aktifkan *Tampilkan peta dengan titik lokasi* (GPS ikut menyala). Peta mini dengan
   pin merah ditempel di samping stempel. Butuh internet; peta dari OpenStreetMap.
6. **Logo**: tambah maksimal 2 logo. Tiap logo punya 9 pilihan posisi (kotak 3×3) dan penggeser ukuran.
   Logo tersimpan di HP sehingga tidak perlu dipilih ulang.
7. **Format tanggal**: sama seperti operator. Ada 4 format bawaan; tambah format sendiri, format
   tersimpan otomatis, lalu tinggal ketuk untuk memakai (× untuk menghapus). Kode yang dipakai:

   | Kode | Hasil | Kode | Hasil |
   |---|---|---|---|
   | `dddd` | Sabtu | `mmmm` | Desember |
   | `ddd` | Sab | `mmm` | Des |
   | `dd` / `d` | 06 / 6 | `mm` / `m` | 01 / 1 |
   | `yyyy` | 2026 | `yy` | 26 |

   Teks biasa ditulis dalam tanda kutip, misalnya `"Tgl." dd/mm/yyyy` → Tgl. 26/12/2026.
   Di pengaturan ada tombol kode, jadi tidak perlu menghafal.
8. **Catatan**: sama seperti operator. Tulis catatan (maks. 3 baris, misalnya nama proyek dan blok),
   tekan *Tambah catatan*; catatan tersimpan dan langsung dipakai. Berikutnya tinggal ketuk untuk
   memakai, ketuk lagi untuk melepas, × untuk menghapus.
9. Pengaturan lain (kanan atas): posisi, ukuran, gaya, 12/24 jam, detik, dan zona waktu.
   Semua tersimpan otomatis.

## Catatan teknis

- Waktu stempel diambil dari EXIF foto bila ada, jika tidak dari tanggal file foto.
- GPS: foto kamera memakai lokasi HP saat itu; foto galeri memakai lokasi yang tersimpan di foto
  (tidak memakai lokasi saat ini, supaya tidak salah tempat).
- Nama operator, pengaturan, dan logo disimpan di penyimpanan browser HP. Di iPhone, pasang ke
  layar utama agar data ini tidak terhapus otomatis oleh Safari.
- Peta memakai server OpenStreetMap (`TILE_URL` di `index.html`). Server ini gratis untuk pemakaian
  ringan; jika dipakai banyak orang, ganti `TILE_URL` ke penyedia peta berbayar/berlisensi.
- Foto besar diperkecil otomatis ke maksimal ±16 megapiksel (batas kanvas di iPhone).
- Mencoba di komputer: jalankan `python -m http.server 8000` di folder ini, buka `http://localhost:8000`.
- Ingin file APK Android? Setelah di-hosting, alamatnya bisa dibungkus jadi APK lewat PWABuilder.
