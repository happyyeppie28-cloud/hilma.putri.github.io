WEBGIS PUSKESMAS/KLINIK TEGAL TIMUR — PROTOTYPE UI/UX
===================================================

ISI
- index.html: landing page / halaman beranda
- webmap.html: peta interaktif Leaflet
- data/: GeoJSON hasil ekspor QGIS2WEB (disimpan sebagai JavaScript)
- js/, css/, legend/: pustaka dan aset dari ZIP awal

CARA MENJALANKAN
1. Ekstrak seluruh ZIP ke satu folder.
2. Buka index.html melalui browser untuk mencoba. Jika browser memblokir pemuatan data lokal, jalankan server lokal dari folder tersebut:
   Windows: buka terminal di folder hasil ekstrak, lalu jalankan:
   py -m http.server 8000
   Buka http://localhost:8000
3. Klik “Jelajahi Peta” untuk membuka webmap.html.

FITUR
- Dua halaman: landing page dan webmap.
- Layer titik klinik, jaringan jalan, dan poligon kelurahan dari data sumber.
- Warna kelurahan: Kejambon biru, Slerok merah, Panggung oranye, Mangkukusuman/Mangkusuman kuning, Mintaragen hijau.
- Nama kelurahan muncul sebagai tooltip saat pointer berada di atas poligon.
- Titik klinik berada pada pane teratas; popup muncul saat pointer hover dan memuat nama, rating, alamat.
- Panel pencarian, filter rating, daftar hasil, switch layer, ekspor GeoJSON, legenda yang dapat disembunyikan.
- Basemap Google Road, Google Satellite, Google Terrain; kontrol zoom di kanan bawah.
- Tombol Home di kanan atas untuk kembali ke landing page.
- UI responsif dengan font Plus Jakarta Sans dan tema merah-putih.

CATATAN
- Basemap Google membutuhkan koneksi internet. Penggunaan URL tile Google tidak disertai API key; ketersediaan dapat berubah sesuai kebijakan layanan penyedia.
- Data klinik mempertahankan atribut sumber. Rating/alamat dapat kosong bila tidak tersedia di data.
- Nama “puskesmas” dipertahankan sesuai judul tugas, sedangkan data titik pada berkas sumber bernama KlinikPratama_4.
- Prototype untuk tugas akademik; cek kembali atribusi dan ketentuan penggunaan basemap sebelum publikasi.
