# Gambar lokal dan penanda pengganti

Semua gambar raster yang sebelumnya dimuat dari alamat gambar situs kini diarahkan ke file lokal bernomor. File `.contoh` di bawah ini hanya penanda teks, bukan gambar. Aplikasi meminta file `.png` dengan nomor yang sama.

## Cara mengganti penanda

Contoh untuk `interactions/zoom-mosaic/images/1.contoh`:

1. Biarkan atau hapus file `1.contoh`.
2. Letakkan gambar PNG Anda di folder yang sama dengan nama **`1.png`**.
3. Ulangi untuk nomor lainnya.

Nama dan lokasi harus sama persis, termasuk ekstensi huruf kecil `.png`. Mengganti nama JPEG menjadi `.png` saja tidak mengubah format filenya; konversikan gambar ke PNG terlebih dahulu. Sebelum file `.png` tersedia, gambar pada posisi tersebut dapat kosong dan permintaan lokalnya dapat menghasilkan 404.

## Jumlah dan urutan gambar per demo

| Folder demo | Jumlah | Isi / urutan nomor |
|---|---:|---|
| `interactions/cursor-wake/images/` | 18 | Poster nomor 1–18. Poster bawaan yang digambar oleh kode tetap menjadi gambar cadangan sampai PNG pengganti tersedia. |
| `interactions/depth-scroll/images/` | 18 | ID foto sumber berurutan: `20, 37, 13, 43, 25, 29, 41, 39, 14, 07, 22, 18, 42, 01, 21, 26, 23, 47`. |
| `interactions/index-lens/images/` | 12 | ID foto sumber: `04, 06, 08, 09, 16, 32, 34, 38, 45, 46, 13, 21`. |
| `interactions/infinite-2d-grid/images/` | 48 | Foto kisi: `1.png` untuk foto sumber `01`, ..., `48.png` untuk foto sumber `48`. |
| `interactions/light-table/images/` | 13 | `1.png`–`12.png` untuk foto demo `01`–`12`; `13.png` untuk gambar sampul demo di rak utama. |
| `interactions/photo-draw/images/` | 16 | `1.png`–`16.png` untuk foto sumber `01`–`16`. |
| `interactions/scroll-bend/images/` | 8 | ID foto sumber berurutan: `10, 24, 35, 15, 02, 36, 19, 27`. |
| `interactions/spiral-wind/images/` | 36 | Foto sumber `01`–`36`. |
| `interactions/strung-type/images/` | 1 | `1.png` untuk gambar sampul demo di rak utama. Isi demo dibuat dari tipografi yang digambar oleh kode. |
| `interactions/velocity-reel/images/` | 12 | ID foto sumber berurutan: `03, 05, 17, 28, 31, 40, 44, 48, 11, 12, 30, 33`. |
| `interactions/zoom-mosaic/images/` | 48 | Foto kisi: `1.png` untuk foto sumber `01`, ..., `48.png` untuk foto sumber `48`. |

Demo `cursor-wake` awalnya menggunakan ilustrasi poster yang digambar oleh kode, bukan file foto. Kini tersedia 18 gambar lokal opsional untuk mengganti poster tersebut.

## Gambar rak utama dan metadata halaman

Folder `assets/images/` berisi enam penanda bersama:

| File | Kegunaan |
|---|---|
| `1.png` | Gambar atau tekstur dekorasi jam |
| `2.png` | Gambar cetak dekoratif pada rak |
| `3.png` | Tekstur permadani horizontal |
| `4.png` | Tekstur permadani vertikal |
| `5.png` | Ikon tab browser dan ikon aplikasi |
| `6.png` | Gambar pratinjau berbagi sosial (Open Graph) |

Gambar sampul demo lainnya pada rak utama menggunakan kembali PNG dari folder demo yang disebutkan di atas, sehingga tidak memerlukan penanda tambahan. Jumlah keseluruhan adalah **230 penanda di folder demo + 6 penanda bersama = 236 file `.contoh`**.

Seluruh gambar raster menggunakan path lokal. Namun, pustaka JavaScript dan beberapa font masih dapat dimuat dari CDN eksternal. Sumber eksternal non-gambar tersebut tidak diubah.
