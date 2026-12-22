# Laporan Rekayasa Balik — `https://library.jjangik.kr/`

**Tanggal:** 2026-12-22

**Cakupan:** Rekayasa balik situs menggunakan aset live dan rekaman jaringan `.har` yang tersedia di workspace.

## 1. Bukti dan masukan

- **Situs live yang diperiksa:** `https://library.jjangik.kr/` (aset statis diunduh ke `site_dump/`).
- **Rekaman jaringan:** HAR 1.2 / WebInspector. Rekaman mentah yang dianalisis sebelumnya berukuran 7.797.832 byte.
- **Status HAR mentah:** **JSON terpotong/rusak**. Alat REA `inspect_web_network_capture` menolaknya sebagai JSON yang tidak valid (`invalid_request/invalid_input`, “HAR is malformed JSON”). SHA-256 pengamatan parsial: `ecc5db565554423ebb3e815036b5a9a4dd35eafefd1045477f7b86f1731cd03c`.
- **Penyelamatan data:** HAR diperbaiki dengan memangkas data hingga batas entri terakhir yang masih dapat dibaca. **97 entri berhasil dipulihkan.** Rekaman mentah memuat sekitar 570 kemunculan URL, sehingga HAR hasil perbaikan hanya mencakup sebagian data, meskipun konsisten dengan peta aset situs live.
- **Berkas HAR yang tersedia di workspace saat ini:** `library.jjangik.kr.repaired.har` (97 entri) dan `library.jjangik.kr.playwright.full.har` (184 entri). Berkas HAR mentah tidak disertakan di workspace saat ini.

## 2. Ringkasan produk

**“Interaction Library · Jungik Lee”** adalah pameran rak buku dan meja 3D satu halaman tanpa backend aplikasi yang teramati. Dibangun dengan Three.js, situs ini memuat 11 eksperimen interaksi kecil yang ditampilkan sebagai buku atau buku catatan di rak. Pengunjung dapat menjelajahi rak dan tampilan alternatifnya, membuka buku untuk menjalankan interaksi dalam tampilan terbuka atau penuh, serta melihat informasi Tentang dan Kontak.

Teks yang diamati di `shelf.js`:

- Tentang (teks asli): “Whenever I had a spare moment, I built small samples of interactions I wanted to try, the way you jot ideas in a notebook. None of them made it into a real product; they just sat on my server. So I gathered a few and gave them a shelf: an interaction library.”
- Kontak: “Hello.” dan `jjangikk@gmail.com`.
- Hak cipta: “Copyright © Jungik Lee. All rights reserved.”

## 3. Jaringan dan runtime

**Tidak ditemukan API/backend aplikasi.** Lalu lintas yang teramati terdiri dari pengiriman aset statis dan Google Analytics.

| Jenis | Bukti |
|---|---|
| Aset pihak pertama (`library.jjangik.kr`) | `index.html`, `shelf.css?v=177`, `shelf.js?v=316`, `marks.js?v=10`, `sound.js?v=4`, `interactions/registry.js?v=92`, 11 `interactions/*/index.js` berversi, helper bersama `_shared/{stage.js?v=7,stage2d.js?v=2,stage.css,hand.js?v=6,captions.js?v=1}`, serta `style.css`/`data.js`/`art.js` per demo. Pada situs asal terdapat foto `interactions/infinite-2d-grid/photos/*-s.webp` (beserta rujukan ukuran penuh di kode), `print/window-seat.webp`, `rug/words.png`, `rug/words-tall.png`, `clock/words.png`, `interactions/light-table/still.webp`, `interactions/strung-type/still.webp`, `favicon.svg?v=2`, serta CSS font Pretendard dan subset WOFF2. Salinan lokal workspace kini mengganti path gambar raster tersebut dengan path PNG lokal bernomor; lihat bagian 12. |
| Dependensi CDN pihak ketiga | `cdn.jsdelivr.net`: `gsap@3.12.5` (`gsap.min.js`, `Observer.min.js`) dan `three@0.160.0` (`three.module.min.js`, `examples/jsm/geometries/RoundedBoxGeometry.js`, `examples/jsm/utils/BufferGeometryUtils.js`). |
| Analitik | Pemuatan GTM/GA4 `https://www.googletagmanager.com/gtag/js?id=G-PSBJ7YNKP6` hanya dilakukan jika `window.GA_ID` diatur dan nama host adalah `library.jjangik.kr`. HAR hasil perbaikan menunjukkan POST ke `https://www.google-analytics.com/g/collect?...` (204) untuk `page_view` dan `scroll` (`percent_scrolled=90`). |
| Metode/status yang dipulihkan | GET 200/304 untuk aset; POST 204 ke `google-analytics.com/g/collect`; tidak ditemukan endpoint XHR/fetch aplikasi pihak pertama. |

### Penyimpanan dan perilaku terkait privasi

- Kunci `localStorage` `library:sound` menyimpan pilihan suara (`sound.js`).
- Peristiwa GA dikirim melalui `window.gtag("event", ...)`. Peristiwa yang diamati: `sound`, `email_click`, `sample_enter`, dan `notebook_open`.
- Tidak ditemukan endpoint autentikasi, sesi, atau backend.

## 4. Titik masuk dan bootstrap (`index.html`)

- **Metadata/SEO:** judul “Interaction Library · Jungik Lee”; metadata deskripsi, Open Graph, dan Twitter; gambar OG situs asal `https://library.jjangik.kr/og.png`; URL kanonis `https://library.jjangik.kr/`; warna tema `#12100e`; favicon `/favicon.svg?v=2`. Pada salinan lokal saat ini, gambar OG dan ikon diarahkan ke PNG lokal di `assets/images/`.
- **Petunjuk performa:** preconnect/dns-prefetch ke `cdn.jsdelivr.net`; modulepreload untuk Three/addons dan `shelf.js`; preload untuk CSS/font Pretendard dan `shelf.css`.
- **Import map:** `three` diarahkan ke Three 0.160.0 di jsDelivr; `three/addons/` diarahkan ke `examples/jsm` di jsDelivr.
- **Skrip:** GSAP + Observer (defer, CDN), kemudian `./shelf.js?v=316` sebagai modul.
- **DOM/UI awal:** tirai pembuka (`#curtain`, `#curtainCount`, garis), canvas `#room`, vignette/grain, `#label`, `#cards/#tiles`, tombol tutup, `#inHint`, tombol suara (`#sound`), pengalih tampilan (`#views`, kisi/tumpuk), menu Tentang/Kontak, tautan merek ke `jjangik.kr`, `#cursorTag`, `#rows`, dan blok teks `.plain` yang dapat digunakan keyboard/pembaca layar (daftar demo, Tentang, dan kontak `mailto:`).
- **Parameter intro:** `?intro=a|curtain` mengaktifkan kelas/perilaku tirai bernama.

## 5. Arsitektur runtime utama (`shelf.js`)

`shelf.js` adalah pengendali Three.js berukuran besar yang diminifikasi/dibundel dalam satu baris, dengan nama simbol yang disamarkan. Perilaku berikut disimpulkan dari string yang masih terbaca, objek konfigurasi, dan titik-titik alur kontrol.

### 5.1 Boot dan pemuatan

- Impor: Three, `RoundedBoxGeometry`, `mergeGeometries`, registry, marks, dan sound.
- Parameter URL: `intro` (`curtain`/`a`; hash tautan langsung dapat melewati pembukaan tirai), `paper=kraft|mix`, `lite` (pointer kasar/lebar < 760/`?lite`), `calm` (preferensi gerak dikurangi/`?calm`), dan `old`.
- Tirai/pembukaan: indikator hitungan/garis kemajuan, preload dan pemasangan demo, animasi pembukaan kamera/buku; menambahkan kelas pada body/html (`has-opening`, `is-opening`, `is-ready`, `ui-in`, dan lainnya).
- Membangun adegan WebGL: renderer, kamera, lampu, properti ruangan (meja/rak/permadani/kertas/jam/cetakan/buku), serta objek buku/kartu untuk setiap demo dari registry.

### 5.2 Model adegan/konten (hasil inferensi)

- Setiap entri demo memiliki metadata, wadah DOM, objek Three, status sampul/gambar diam, serta status transisi untuk tampilan terbuka/penuh/daftar/kartu.
- Aset/dekorasi yang dirujuk pada situs asal: jam (`clock/words.png`), permadani (`rug/words.png`, `rug/words-tall.png`), kertas/cetakan (`print/window-seat.webp`, kumpulan warna kertas, `paper=kraft|mix`), dan pencahayaan lampu/isian/pantulan.
- `marks.js` menggambar ikon petunjuk/tangan (`KINDS`: `drag, move, scroll, hold, circle, throw, draw, pinch, pass, sideways`) beserta animasi tiap jenis.
- `sound.js` memuat awal berkas MP3 (`./sounds/{riffle-a, riffle-b, riffle-c, close-book, put-away-book, pg1, pg3, pg9, pg12, pg15}.mp3`), mengacak variasi/laju/gain, menyimpan pilihan di `localStorage` (`library:sound`), melanjutkan AudioContext setelah gestur pengguna, dan menjeda saat `visibilitychange`.

### 5.3 Navigasi dan mesin status (teramati)

- **Routing hash:** `#nama-huruf-kecil` (juga cocok dengan ID). Rute awal berasal dari `location.hash`; hash dinormalisasi dengan `replaceState`.
- **`popstate`:** hash membuka demo yang cocok; tanpa hash, tampilan baca/penuh aktif ditutup atau dikembalikan.
- **Buka (`jt`):** memastikan modul dimuat (`wa`), menghangatkan/menangkap pratinjau, mengirim GA `notebook_open`, menganimasikan tampilan terbuka/penuh, lalu menambahkan hash ke riwayat.
- **Masuk ke tampilan baca penuh (`uo`):** mengatur status membaca, mengirim GA `sample_enter`, dan menambahkan hash ke riwayat.
- **Tutup/kembali (`mo`/`wo`/`Bs`):** menghentikan pratinjau/aktivitas, menganimasikan kembali ke rak/tampilan penuh/daftar, dan mengganti URL menjadi pathname saat ditutup.
- **Mount (`wa`):** pemuatan malas dengan `import()` dinamis melalui `entry.loader()`, `mount(el,{onClose:mo})`, lalu loop penghangatan/penangkapan gambar saat idle (`i0`) sampai `handle.settled` (dijeda selama transisi atau saat halaman tersembunyi).
- **Unmount (`s0`):** memanggil `handle.unmount()` secara defensif.
- **Status body/tampilan yang diamati:** `is-in`, `is-reading`, `is-long`, `is-leaving-shelf`, `is-showing`, `is-holding`, `is-listed`, `is-tagged`, `is-used`, `is-ready`; `data-shown` untuk Tentang/Kontak.
- **Kontrol interaksi:** hover/raycast, kemiringan/tahan/seret kartu, label/penambat kursor, baris atau sampul daftar, tombol tutup, dan tombol suara.
- **Aksesibilitas/tampilan alternatif:** blok `.plain` menyediakan tautan sungguhan ke demo, Tentang, dan Kontak, termasuk `mailto:`.

### 5.4 Kontrak runtime demo interaktif

Modul mengekspor `meta` dan `mount` (sesuai penggunaan registry). `mount(container, {onClose})` mengembalikan objek kendali yang dipakai rak:

- `setActive(bool)`, `setRunning(bool)`, `setPreview(bool)`, `rest()`, `capture(scale?) -> canvas`, `unmount()`.
- Properti baca: `settled`, `moving`, opsional `tips`, opsional `ground`.
- Beberapa modul menyediakan fungsi tambahan (`assemble`, `speed`, `at`, `view`, dan lainnya) yang digunakan bila tersedia.

## 6. Fungsi bantu bersama

- **`_shared/stage.js` (Three.js/ortografis):** membuat DOM mount/petunjuk `.ixs`, adegan/kamera/renderer WebGL, penanganan resize, loop RAF, siklus aktif/pratinjau/berjalan, `capture()` berskala DPR, penantian kondisi diam saat dinonaktifkan, hook `tips()`, dan penggambaran ulang tekstur setelah font siap (`P`).
- **`_shared/stage2d.js` (canvas 2D):** siklus serupa untuk demo canvas; menyediakan `clamp`, `smooth`, `follow`, `EASE`, `rng`, `tracker`, `loadImage`, dan `photoUrl`. Pada salinan lokal yang telah diubah, `photoUrl` memetakan ID foto ke file bernomor di folder demo terkait, misalnya `interactions/<nama-demo>/images/N.png`.
- **`_shared/hand.js`:** animasi tangan/pointer untuk demonstrasi seret/gulir (`pointerHand`, `dragHand`, `scrollHand`, `tipsOf`) yang digunakan dalam pratinjau/petunjuk.
- **`_shared/captions.js`:** peta teks judul (`CAPTIONS`) dan kumpulan bernama (`SETS`) yang digunakan modul.
- **`_shared/stage.css`:** gaya bersama untuk petunjuk/status aktif demo.

## 7. Daftar 11 demo interaktif

Sumber daftar: `interactions/registry.js` (impor dinamis per modul).

| No. | ID/nama hash | Modul | Kategori metadata | Perilaku berdasarkan sumber |
|---:|---|---|---|---|
| 1 | `infinite-2d-grid` | `interactions/infinite-2d-grid/index.js` | Tata letak · Seret | Kisi kartu DOM (bukan Three) di `.grid-viewport`; memuat foto sesuai kebutuhan dari `images/{nomor}.png` menggunakan data (48 foto, nada warna/tag) dan teks keterangan. Mendukung geser kisi 2D tanpa ujung dengan inersia, bilah/persentase pemuatan, ukuran ubin responsif, serta status pointer/tahan. |
| 2 | `cursor-wake` | `interactions/cursor-wake/index.js` | Three.js · Kursor · Tanpa klik | Dinding kartu poster Three ortografis (seni dari `velocity-reel/art.next.js`, `HUNG`). Gerakan pointer mendorong poster dengan kecepatan/pegas; berhenti di atas poster akan membukanya/memperbesarnya dengan cincin kemajuan; ada animasi tangan pratinjau. Shader khusus menangani sudut membulat, pemisahan warna, redup/transparansi, dan cincin kursor. Salinan lokal menyediakan 18 gambar poster PNG opsional dengan gambar buatan kode sebagai cadangan. |
| 3 | `velocity-reel` | `interactions/velocity-reel/index.js` | Three.js · Kecepatan gulir · Shader | Gulungan foto vertikal (`SETS.skew` + teks keterangan/nada warna). Kecepatan scroll/roda/seret mengendalikan distorsi, peregangan, dan jejak shader; gerakan berhenti pada bingkai dan menampilkan judul. Memakai tekstur gambar, shader Three, dan demonstrasi tangan untuk gulir. |
| 4 | `depth-scroll` | `interactions/depth-scroll/index.js` | Three.js · Gulir sebagai kedalaman | Gulir menggerakkan sudut pandang melewati foto-foto yang ditempatkan dalam kedalaman; kemiringan/paralaks mengikuti pointer. Skala/posisi/pudar bergantung pada kedalaman; ada kartu teks keterangan dan demonstrasi tangan untuk gulir. |
| 5 | `index-lens` | `interactions/index-lens/index.js` | Three.js · Posisi hover · Tipografi | Daftar judul tempat kursor berfungsi sebagai kaca pembesar: baris yang disorot membesar, baris tetangga bergeser, dan foto terkait mengikuti sebagai kartu lensa. Memakai tekstur judul (`velocity-reel/art.js`) dan foto, serta demonstrasi tangan untuk pointer. |
| 6 | `scroll-bend` | `interactions/scroll-bend/index.js` | Three.js · Kecepatan gulir · Shader | Daftar/kolom yang melengkung mengikuti kecepatan: membengkok dekat tengah bidang pandang dan melengkung seperti lembaran searah gerak, lalu kembali rata. Memakai canvas pelat/garis (`art.js`), tekstur foto, shader vertex/fragment khusus, dan demonstrasi tangan untuk gulir. |
| 7 | `zoom-mosaic` | `interactions/zoom-mosaic/index.js` | Canvas · Perbesar · Mozaik | Dari jauh, satu gambar didekati oleh mozaik ubin foto; saat diperbesar, foto dan teks keterangannya terlihat. Mendukung roda/pinch/seret/gestur dengan gerakan kamera yang meluncur, pencocokan nada warna ubin, serta pemuatan foto lokal bernomor. |
| 8 | `spiral-wind` | `interactions/spiral-wind/index.js` | Canvas · Gerak melingkar · Perspektif | Gambar sampul piringan membentuk spiral dan berputar dengan seret melingkar/gulir/tombol; momentum berlanjut setelah dilepas lalu berhenti pada item. Piringan depan dapat bergeser/berputar saat berhenti. Memakai proyeksi perspektif dan animasi tangan pratinjau. |
| 9 | `light-table` | `interactions/light-table/index.js` | Canvas · Lempar · Gesekan | Cetakan di atas meja cahaya dapat diambil/diseret/dilempar; bergerak berayun dari titik pegangan, meluncur dengan gesekan, bertumbukan dan memantulkan cahaya, lalu terangkat/mendarat. Foto dirender ke canvas dan warnanya diambil untuk efek cahaya. |
| 10 | `photo-draw` | `interactions/photo-draw/index.js` | Canvas · Menggambar · Menempatkan | Pengguna menggambar garis; foto muncul di sepanjang garis, diwarnai sesuai posisi, lalu mengecil/memudar. Mendukung gambar dengan pointer dan goresan demo terprogram; memakai aset foto bersama dan teks keterangan. |
| 11 | `strung-type` | `interactions/strung-type/index.js` | Canvas · Petik · Pegas | Teks “INTERACTION / LIBRARY” digambar sebagai bentuk huruf kawat satu garis. Huruf miring/bergoyang; sapuan pointer cepat memetik ruas-ruasnya dan memicu getaran massa-pegas, perubahan warna, serta cincin yang memudar. |

**Data/aset bersama:** `infinite-2d-grid/data.js` berisi 48 entri foto dan palet nada warna; foto dipakai ulang oleh beberapa modul. `captions.js` menyediakan teks/judul dan kumpulan foto. `velocity-reel/art*.js` dipakai oleh `cursor-wake`, `index-lens`, `velocity-reel`, dan `scroll-bend`.

## 8. Catatan visual, UI, dan UX

- **Token desain:** sans-serif Pretendard Variable; palet tinta/halo hangat (`--fg #f1ece2`, latar gelap `#0b0a09`); lapisan vignette dan grain (grain dinonaktifkan pada `html.lite`).
- **Petunjuk interaksi:** `.ixs-hint`/petunjuk modul ditampilkan saat aktif dan disembunyikan setelah gerakan (`has-moved`).
- **Responsivitas/perangkat pointer kasar:** mode `lite`, penyesuaian media query/pointer-coarse, serta `touch-action: none` pada stage/canvas.
- **Aksesibilitas:** blok teks/tautan `.plain`; kontrol berlabel (`aria-label`, `aria-pressed`); gaya `focus-visible`; dukungan pengurangan gerakan (`prefers-reduced-motion`/`?calm`).

## 9. Detail implementasi penting

- **Pemuatan untuk performa:** modulepreload/import map, aset berversi, impor dinamis malas per demo, penangkapan/penghangatan bingkai saat idle (`capture()` pada DPR lebih rendah) untuk gambar diam/kartu, dan pembatasan DPR.
- **Pratinjau/demo:** interaksi mendukung demonstrasi tangan terprogram (`_shared/hand.js`) dan `tips()` untuk petunjuk pratinjau rak.
- **Tautan langsung berbasis status:** setiap demo memiliki hash; parameter URL mengendalikan intro/kertas/lite/calm.
- **Siklus hidup defensif:** unmount diberi pengaman; pemuatan dicoba ulang (penghitung `?again=`) bila mount gagal; ada jalur cadangan untuk memuat ulang.
- **Minifikasi:** `shelf.js` sangat diminifikasi (nama simbol disamarkan); analisis berdasarkan string dan titik alur kontrol, bukan dekompilasi penuh per simbol.

## 10. Keterbatasan dan hal yang belum diketahui

- **HAR tidak lengkap:** HAR hasil perbaikan memuat 97 entri (89 dari `library.jjangik.kr`, 5 dari `cdn.jsdelivr.net`, 2 dari Google Analytics, 1 dari Google Tag Manager). Ekor rekaman yang hilang mungkin memuat permintaan tambahan, misalnya foto/font/audio.
- **Aset asli tidak seluruhnya disalin:** file gambar asli, font, gambar permadani/jam/cetakan, MP3, dan gambar OG tidak seluruhnya tersedia pada dump awal. Workspace kini menyediakan 236 penanda `.contoh` untuk posisi gambar dan mengonfigurasi path PNG lokal; PNG sebenarnya tetap harus disediakan pengguna.
- **`shelf.js` belum sepenuhnya dideobfuscate:** matematika kamera/transisi secara persis dan beberapa nama internal masih berupa inferensi. Kontrak yang terlihat, rute, peristiwa, aset, dan status memiliki bukti.
- **Audio belum diperiksa:** `sound.js` merujuk `./sounds/*.mp3`, tetapi tidak ada permintaan MP3 pada bagian HAR yang berhasil dipulihkan. Berkas audio diperkirakan diminta saat suara diaktifkan.
- **Belum sepenuhnya luring:** dependensi JavaScript dan sebagian font tetap dapat diminta dari CDN, meskipun gambar raster telah diarahkan ke path lokal.

## 11. Artefak analisis lokal

- `library.jjangik.kr.repaired.har` — HAR parsial hasil penyelamatan (97 entri).
- `library.jjangik.kr.playwright.full.har` — HAR Playwright yang lebih lengkap (184 entri).
- `site_dump/` — salinan aset HTML/CSS/JavaScript/data/seni yang digunakan untuk analisis.
- `site_dump/IMAGE-MOCKUPS.md` — panduan dan pemetaan penanda gambar lokal.
- `site_dump/interactions/*/images/*.contoh` dan `site_dump/assets/images/*.contoh` — 236 penanda teks untuk posisi PNG lokal.

## 12. Perubahan gambar lokal pada workspace

Untuk memudahkan penggantian semua gambar dengan gambar milik pengguna, salinan `site_dump/` telah diubah agar gambar raster dimuat dari path lokal bernomor, bukan path gambar situs asal. Konfigurasi menyebut nama `.png`, sedangkan file `.contoh` hanya penanda teks yang perlu dipasangkan dengan PNG sebenarnya.

- Folder per demo mengikuti ID modul, misalnya `interactions/zoom-mosaic/images/1.png` (bukan nama singkat `zoom`).
- Foto yang dipakai beberapa demo memiliki urutan lokal masing-masing agar setiap demo dapat dikustomisasi secara independen.
- Gambar sampul rak memakai ulang file demo yang ditentukan; enam aset dekorasi/metadata disimpan di `assets/images/1.png` sampai `6.png`.
- `cursor-wake` memiliki 18 posisi gambar poster opsional; poster yang dibuat kode tetap menjadi cadangan jika PNG belum tersedia. `strung-type` sendiri menggambar tipografi lewat kode, tetapi tersedia satu gambar untuk sampulnya di rak.
- Untuk memasang gambar, tambahkan file PNG yang benar-benar berformat PNG dengan nama nomor yang sesuai di samping `.contoh`. Sebelum file tersebut ada, permintaannya dapat menghasilkan 404 lokal.
- Perubahan ini hanya berlaku pada salinan lokal di workspace dan tidak mengubah situs live.
