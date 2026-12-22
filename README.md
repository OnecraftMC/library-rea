# library-rea

Ruang kerja untuk merekayasa balik **[Interaction Library · Jungik Lee](https://library.jjangik.kr/)**.

Repositori ini mengumpulkan rekaman jaringan, salinan aset situs, dan laporan analisis tentang cara kerja situs sasaran berdasarkan bukti yang diamati: struktur, aset, perilaku saat dijalankan, dan modul interaksi.

## Isi repositori

| Lokasi | Keterangan |
|---|---|
| `REVERSE-ENGINEERING-library.jjangik.kr.md` | Laporan utama tentang arsitektur, navigasi, kontrak saat dijalankan, dan setiap demo interaktif. |
| `library.jjangik.kr.repaired.har` | Rekaman HAR yang diperbaiki dan dipangkas; cakupannya sebagian (97 entri). |
| `library.jjangik.kr.playwright.full.har` | Rekaman HAR yang diambil dengan Playwright (184 entri). |
| `site_dump/` | Salinan HTML, CSS, JavaScript, data, dan modul interaksi situs untuk dianalisis. Kini juga memuat jalur gambar lokal bernomor dan penanda `.contoh`. |
| `package.json` / `package-lock.json` | Metadata alat lokal; Playwright tercantum sebagai dependensi pengembangan untuk perekaman. |

## Ringkasan situs sasaran

`library.jjangik.kr` adalah pameran rak buku dan meja 3D satu halaman tanpa backend aplikasi yang teramati. Situs ini dibuat dengan **Three.js** dan GSAP, serta menampilkan 11 eksperimen interaksi kecil sebagai buku atau buku catatan. Pengunjung dapat menjelajahi rak dan tampilan alternatifnya, membuka buku untuk mencoba interaksi, serta membaca bagian Tentang dan Kontak.

Temuan utama (rincian ada di laporan):

- Titik masuk: `site_dump/index.html`, yang menyiapkan halaman dan memuat `shelf.js`.
- Pengendali utama: `site_dump/shelf.js` untuk adegan 3D, navigasi berbasis hash, dan pemuatan demo sesuai kebutuhan.
- Daftar demo: `site_dump/interactions/registry.js` (11 modul di `site_dump/interactions/`).
- Fungsi bantu bersama: `site_dump/interactions/_shared/`.
- Penyimpanan dan telemetri yang teramati: kunci `localStorage` `library:sound` dan peristiwa GA4 seperti `page_view`, `scroll`, `sound`, `email_click`, `sample_enter`, dan `notebook_open`.

## Laporan analisis

Baca laporan lengkap di:

- [`REVERSE-ENGINEERING-library.jjangik.kr.md`](./REVERSE-ENGINEERING-library.jjangik.kr.md)

## Catatan

- Rekaman HAR awal yang dianalisis rusak atau terpotong. `library.jjangik.kr.repaired.har` diselamatkan dengan memangkas data sampai batas entri terakhir yang masih dapat dibaca, sehingga cakupannya hanya sebagian.
- `node_modules/` tidak dimaksudkan untuk dimasukkan ke repositori; `.gitignore` sudah mengabaikannya.
- Repositori ini ditujukan untuk analisis dan dokumentasi. Hak atas konten serta aset asli tetap milik pemiliknya, Jungik Lee / library.jjangik.kr.

## Mengganti gambar dengan file lokal

Salinan di `site_dump/` telah diatur untuk memuat gambar raster dari file PNG lokal bernomor, bukan dari path gambar asli situs. Perubahan ini hanya berlaku pada salinan lokal di workspace dan **tidak mengubah situs live** `library.jjangik.kr`.

### Cara mengganti penanda gambar

Setiap file `N.contoh` adalah penanda teks, **bukan file gambar**. Untuk memasang gambar:

1. Buka folder demo yang disebutkan di tabel berikut.
2. Letakkan file gambar PNG bernomor sama di folder `images/` tersebut. Contoh: tambahkan `1.png` di `site_dump/interactions/zoom-mosaic/images/` untuk mengisi posisi `1.contoh`.
3. Ulangi untuk nomor lainnya.

File `.contoh` boleh dibiarkan atau dihapus. Halaman hanya meminta file `.png`; sebelum PNG tersedia, gambar dapat kosong atau permintaan lokal menghasilkan 404. Mengganti nama JPEG menjadi `.png` tidak mengubah formatnya—konversikan file ke PNG terlebih dahulu. Nama file dan ekstensi harus sama persis, termasuk huruf kecil pada `.png`.

### Jumlah dan pemetaan gambar per demo

| Folder demo | Jumlah | Isi / pemetaan nomor |
|---|---:|---|
| `site_dump/interactions/cursor-wake/images/` | 18 | `1.png`–`18.png` mengganti 18 poster yang semula dibuat oleh kode. Poster bawaan tetap menjadi gambar cadangan sampai gambar lokal berhasil dimuat. |
| `site_dump/interactions/depth-scroll/images/` | 18 | Urutan ID foto sumber: `20, 37, 13, 43, 25, 29, 41, 39, 14, 07, 22, 18, 42, 01, 21, 26, 23, 47`. |
| `site_dump/interactions/index-lens/images/` | 12 | Urutan ID foto sumber: `04, 06, 08, 09, 16, 32, 34, 38, 45, 46, 13, 21`. |
| `site_dump/interactions/infinite-2d-grid/images/` | 48 | `1.png` untuk foto sumber `01`, `2.png` untuk `02`, hingga `48.png` untuk `48`. |
| `site_dump/interactions/light-table/images/` | 13 | `1.png`–`12.png` untuk foto demo `01`–`12`; `13.png` untuk gambar sampul demo pada rak utama. |
| `site_dump/interactions/photo-draw/images/` | 16 | `1.png`–`16.png` masing-masing untuk foto sumber `01`–`16`. |
| `site_dump/interactions/scroll-bend/images/` | 8 | Urutan ID foto sumber: `10, 24, 35, 15, 02, 36, 19, 27`. |
| `site_dump/interactions/spiral-wind/images/` | 36 | `1.png` untuk foto sumber `01`, berurutan sampai `36.png` untuk `36`. |
| `site_dump/interactions/strung-type/images/` | 1 | `1.png` untuk gambar sampul demo pada rak. Isi demo berupa tipografi yang digambar oleh kode dan tidak memakai foto. |
| `site_dump/interactions/velocity-reel/images/` | 12 | Urutan ID foto sumber: `03, 05, 17, 28, 31, 40, 44, 48, 11, 12, 30, 33`. |
| `site_dump/interactions/zoom-mosaic/images/` | 48 | `1.png` untuk foto sumber `01`, `2.png` untuk `02`, hingga `48.png` untuk `48`. |

Demo `cursor-wake` semula menggunakan ilustrasi poster buatan kode, bukan file foto. Delapan belas posisi gambar lokal disediakan agar posternya juga dapat diganti.

### Gambar bersama untuk rak dan metadata halaman

Simpan file berikut di `site_dump/assets/images/`:

| File | Kegunaan |
|---|---|
| `1.png` | Gambar atau tekstur dekorasi jam |
| `2.png` | Gambar cetak dekoratif di rak |
| `3.png` | Tekstur permadani horizontal |
| `4.png` | Tekstur permadani vertikal |
| `5.png` | Ikon tab browser dan ikon aplikasi |
| `6.png` | Gambar pratinjau berbagi sosial (Open Graph) |

Gambar sampul demo lain pada rak menggunakan kembali file bernomor dari folder demo terkait, jadi tidak membutuhkan posisi tambahan. Jumlah keseluruhan adalah **230 penanda gambar di folder demo + 6 penanda bersama = 236 file `.contoh`**. Grid dan mosaic memiliki salinan posisi foto masing-masing agar kedua demo dapat diubah secara terpisah.

Gambar raster kini menggunakan path lokal. Namun, halaman belum sepenuhnya luring: Three.js, GSAP, dan beberapa font masih dapat dimuat dari CDN eksternal. Catatan teknis gambar juga tersedia di [`site_dump/IMAGE-MOCKUPS.md`](./site_dump/IMAGE-MOCKUPS.md).

## Menjalankan salinan lokal

Salinan situs ini bersifat statis. Untuk melihatnya, sajikan folder `site_dump/` dengan server file statis, misalnya:

```bash
npx serve site_dump
# atau
python3 -m http.server -d site_dump 8080
```

> Beberapa fitur dapat berperilaku berbeda saat tidak dibuka dari origin aslinya. CDN eksternal atau analitik juga mungkin tidak tersedia ketika luring.
