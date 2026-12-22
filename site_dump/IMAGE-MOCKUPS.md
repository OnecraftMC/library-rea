# Gambar lokal dan slot mockup

Semua gambar yang sebelumnya diminta dari path gambar situs diganti menjadi path lokal bernomor. File `.contoh` di bawah hanya penanda teks; aplikasi meminta pasangan `.png` dengan nomor yang sama.

## Cara mengganti placeholder

Contoh untuk `interactions/zoom-mosaic/images/1.contoh`:

1. Hapus atau biarkan file `1.contoh`.
2. Taruh gambar PNG Anda pada folder yang sama dengan nama **`1.png`**.
3. Ulangi untuk nomor lain.

Nama dan lokasi harus sama persis, termasuk huruf kecil `.png`. Mengubah nama JPEG menjadi `.png` saja tidak mengubah format filenya; konversikan gambar ke PNG terlebih dahulu. Sebelum gambar `.png` tersedia, slot tersebut memang dapat terlihat kosong atau menghasilkan 404 lokal.

## Slot per demo

| Folder demo | Jumlah | Isi / urutan nomor |
|---|---:|---|
| `interactions/cursor-wake/images/` | 18 | Poster 1–18. Gambar poster bawaan yang dibuat oleh kode tetap menjadi fallback sampai PNG pengganti tersedia. |
| `interactions/depth-scroll/images/` | 18 | Foto dengan ID sumber berurutan: `20, 37, 13, 43, 25, 29, 41, 39, 14, 07, 22, 18, 42, 01, 21, 26, 23, 47`. |
| `interactions/index-lens/images/` | 12 | Foto: `04, 06, 08, 09, 16, 32, 34, 38, 45, 46, 13, 21`. |
| `interactions/infinite-2d-grid/images/` | 48 | Foto grid; `1.png` untuk foto `01`, ..., `48.png` untuk foto `48`. |
| `interactions/light-table/images/` | 13 | `1.png`–`12.png` untuk foto demo `01`–`12`; `13.png` untuk gambar sampul demo di rak utama. |
| `interactions/photo-draw/images/` | 16 | Foto `01`–`16`. |
| `interactions/scroll-bend/images/` | 8 | Foto: `10, 24, 35, 15, 02, 36, 19, 27`. |
| `interactions/spiral-wind/images/` | 36 | Foto `01`–`36`. |
| `interactions/strung-type/images/` | 1 | `1.png` untuk gambar sampul demo di rak utama. Isi demo itu sendiri adalah tipografi yang digambar oleh kode. |
| `interactions/velocity-reel/images/` | 12 | Foto: `03, 05, 17, 28, 31, 40, 44, 48, 11, 12, 30, 33`. |
| `interactions/zoom-mosaic/images/` | 48 | Foto grid; `1.png` untuk foto `01`, ..., `48.png` untuk foto `48`. |

Demo `cursor-wake` memakai ilustrasi poster yang sebelumnya digambar oleh kode, bukan file foto. Kini tersedia 18 slot lokal opsional untuk mengganti posternya.

## Gambar rak utama dan metadata

`assets/images/` berisi 6 slot bersama:

| File | Kegunaan |
|---|---|
| `1.png` | Gambar/tekstur dekorasi jam |
| `2.png` | Gambar cetak dekoratif pada rak |
| `3.png` | Tekstur rug horizontal |
| `4.png` | Tekstur rug vertikal |
| `5.png` | Favicon dan ikon aplikasi |
| `6.png` | Pratinjau berbagi sosial (Open Graph) |

Gambar sampul untuk demo lain pada rak utama memakai ulang PNG dari folder demo yang tercantum di atas, bukan slot tambahan. Jumlah keseluruhan adalah **230 slot demo + 6 slot bersama = 236 file `.contoh`**.

Gambar raster kini memakai path lokal. Script/library dan kemungkinan font eksternal masih dapat dimuat dari CDN; itu bukan permintaan gambar dan tidak diubah oleh pekerjaan ini.
