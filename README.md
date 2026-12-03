# INF105-StrukturData-250403010052
# Nama = Ari Dwi Syahputra 
# NIM = 250403010052

1.Pohon ini bukan Full karena node C hanya memiliki satu anak, bukan Complete karena posisi anak kiri C kosong sementara anak kanannya (F) terisi, bukan Perfect karena tidak Full, 

2.Penghitungan ukuran dan penghapusan direktori wajib memakai Post-Order
(LRN) karena folder induk bergantung pada isinya, sehingga anak harus
diproses lebih dulu.

Ukuran total: ukuran sebuah folder adalah jumlah ukuran seluruh
isinya. Pada Post-Order, ukuran anak sudah diketahui saat induk
diproses. Pada Pre-Order, induk dikunjungi lebih dulu sebelum ukuran
anaknya diketahui, sehingga hasilnya belum bisa dihitung.
Penghapusan: folder yang masih berisi file atau subfolder tidak
dapat dihapus. Post-Order menghapus isi lebih dulu baru induknya,
sedangkan Pre-Order menghapus induk lebih dulu sehingga isinya gagal
dihapus atau menjadi data yatim (orphan).

Contoh: ukuran Dokumen (3000 KB) baru bisa dihitung setelah Skripsi.pdf
(2400 KB) dan Laporan.docx (600 KB) selesai diproses.

3.Tidak, pohon tidak selalu bisa direkonstruksi secara unik hanya dari
Pre-Order dan Post-Order.karena jika sebuah simpul hanya punya satu anak, kedua urutan itu
tidak menunjukkan apakah anak tersebut berada di kiri atau di kanan.
Pada In-Order, posisi itu terlihat karena anak kiri dicatat sebelum
induk dan anak kanan dicatat sesudah induk.
## Hasil Eksekusi Program

### Tugas 1
![Hasil Tugas 1](png/nomer-1.png)

### Tugas 2
![Hasil Tugas 2](png/nomer-2.png)

### Tugas 3
![Hasil Tugas 3](png/nomer-3.png)

## Hasil Unittest

![Hasil Unittest](png/unittest.png)