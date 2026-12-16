# SlideOps — Pembuat Laporan Slide & Presentasi PWA

**SlideOps** adalah aplikasi web progresif (*single-file* PWA) untuk menyusun, mengedit, dan mengekspor laporan presentasi PowerPoint (`.pptx`) secara langsung melalui browser desktop maupun ponsel. Seluruh antarmuka dan alur kerja dirancang untuk pelaporan operasional toko, dokumentasi visual, serta penyajian tabel data Excel yang rapi.

## Fitur Utama

### 1. Impor & Edit Template `.pptx`
- **Mode Kunci Template**: Mengimpor file `.pptx` yang sudah ada dan mempertahankan desain master/layout asli saat ekspor (menggunakan manipulasi OOXML via JSZip).
- **Parser OOXML (`ORIG_PARSER_VER = 5`)**: Mendukung rendering elemen asli slide termasuk bullet panah merah (`U+2B9A` / Wingdings / Dingbats), warna bullet (`<a:buClr>`), ukuran proporsional (`<a:buSzPct>`), serta jarak aman di bawah garis header.
- **Mode Putih Polos**: Opsi melepas kunci template untuk membangun slide bersih menggunakan PptxGenJS.

### 2. Impor & Editor Tabel Excel (`.xlsx`, `.xls`, `.csv`, `.tsv`)
- **Multi-Format**: Mendukung file `.xlsx`, `.xls` (termasuk ekspor HTML-table), `.csv`, `.tsv`, dan `.txt` dengan deteksi pemisah otomatis (`;`, `,`, `\t`) serta UTF-8 BOM.
- **Dukungan Multi-Header & Lewati Baris**: Ketuk tombol **H** pada pratinjau untuk menandai lebih dari 1 baris sebagai header, atau **×** untuk melewati baris tertentu dengan urutan baris 1:1 antara pratinjau dan slide.
- **Otomatis Hapus Kotak Sel Kosong**: Sel tanpa isi (misalnya pada struktur multi-header bertingkat) otomatis dibuat transparan tanpa kotak maupun garis tepi di pratinjau, kanvas slide, gambar PNG, dan ekspor `.pptx` (opsi dapat diatur lewat kotak centang di modal impor).
- **Pewarnaan Persentase Otomatis**: Menandai persentase ≥80% (hijau) dan <50% (merah) secara otomatis.
- **Editor Tabel Langsung di Kanvas**:
  - Ubah teks sel langsung (*tap* / *double-tap*).
  - Atur cakupan edit (`Sel`, `Kolom`, `Baris`), ukuran font (`A-`/`A+`), tebal (`B`), miring (`I`), perataan (`L/C/R`), warna teks, warna isi sel, lebar kolom (`Lebar −/+` atau seret tepi), dan tinggi baris (`Tinggi −/+` atau seret tepi).
  - Hapus isi sekaligus kotak sel (**− Sel**), hapus kolom (**− Kolom**), hapus baris (**− Baris**), hapus sheet tidak terpakai (**Hapus**), atau hapus tabel (**Hapus Tabel**).
- **Opsi Output**: Sisipkan sebagai **Tabel Asli PowerPoint (Bisa Diedit)** atau **Gambar Tabel Tajam (HD PNG)**.

### 3. Studio Kolase Foto & Foto Bebas
- **Mode Tata Letak Adaptif**: Pilihan tata letak **Sesuai Foto** (otomatis mengikuti rasio foto) dan **Landscape** dengan latar belakang transparan tanpa kotak abu-abu.
- **Posisi Bebas & Muat ke Foto Bebas**: Menyisipkan foto satuan atau hasil kolase ke area bebas di slide, lengkap dengan rotasi, ubah ukuran, dan kolom *caption* yang membesar otomatis dan ikut terekspor sebagai textbox ke `.pptx`.

### 4. Textbox Bebas, Pratinjau & Ekspor
- Menu **+ Sisipkan** dan toolbar pemformatan responsif untuk perangkat seluler.
- Pratinjau layar penuh (*Fullscreen Preview*), duplikat/hapus/urutkan slide, undo/redo, serta penyimpanan otomatis ke `localStorage`.
- Ekspor ke `.pptx` (PowerPoint) dan `.png` (gambar slide aktif).

## Teknologi yang Digunakan

Seluruh aplikasi dikemas dalam satu file HTML mandiri (`scandia_botani_pwa.html`) menggunakan:
- [Tailwind CSS 3.4.17](https://www.google.com/search?q=https%3A%2F%2Ftailwindcss.com%2F)
- [Lucide Icons 0.460.0](https://www.google.com/search?q=https%3A%2F%2Flucide.dev%2F)
- [JSZip 3.10.1](https://www.google.com/search?q=https%3A%2F%2Fstuk.github.io%2Fjszip%2F)
- [PptxGenJS 3.12.0](https://www.google.com/search?q=https%3A%2F%2Fgitbrent.github.io%2FPptxGenJS%2F)
- [SheetJS (xlsx) 0.18.5](https://www.google.com/search?q=https%3A%2F%2Fsheetjs.com%2F)
- Web App Manifest tersemat (*inline base64*) untuk instalasi PWA.

## Cara Menggunakan & Deploy ke GitHub Pages

1. **Jalankan Lokal**: Buka file `scandia_botani_pwa.html` langsung di browser modern (Chrome, Edge, Safari).
2. **Deploy ke GitHub Pages**:
   - Unggah `scandia_botani_pwa.html` dan `README.md` ke repositori GitHub Anda.
   - Jika ingin diakses langsung dari root domain GitHub Pages, salin atau ubah nama `scandia_botani_pwa.html` menjadi `index.html`.
   - Aktifkan **Settings → Pages → Deploy from a branch** pada cabang `main`.

## Catatan Pembaruan Terbaru

- **Otomatisasi Sel Kosong Multi-Header**: Menambahkan opsi bawaan *Otomatis hapus kotak sel kosong* pada modal impor Excel, memindahkan warna latar belakang baris ke level sel (`<td>`/`<th>`), serta memperbarui ekspor PNG dan PptxGenJS agar sel kosong benar-benar transparan tanpa garis tepi.
- **Tombol `− Sel` Tanpa Kotak**: Menghapus teks sekaligus menyembunyikan kotak dan border sel baik di kanvas maupun saat ekspor `.pptx` (otomatis muncul kembali jika sel diisi teks baru).
- **Multi-Header & Kelola Sheet**: Menambahkan tombol ketuk **H** (header) dan **×** (lewati baris) di pratinjau Excel, tombol hapus sheet, hapus kolom/baris, serta penyesuaian lebar kolom proporsional.
- **Perbaikan Template `.pptx`**: Memperbaiki z-index tabel Excel di atas layer template yang diunggah, spasi antara header dan garis pembatas, serta rendering panah merah (`U+2B9A`).
- **Kolase & Foto Bebas**: Menambahkan ekspor caption Foto Bebas ke `.pptx`, mode kolase adaptif *Sesuai Foto* & *Landscape*, serta dukungan impor `.csv` dan `.xls`.
