# Kimia Farma Performance Analytics 2020-2023

Proyek *Final Task* Rakamin Academy x Kimia Farma (Big Data Analytics, Project-Based Internship).
Tujuannya mengevaluasi kinerja bisnis Kimia Farma tahun 2020-2023 menggunakan Google BigQuery dan Looker Studio.

## Tools
- Google BigQuery (SQL)
- Google Looker Studio
- GitHub

## Dataset
| Tabel | Isi |
|---|---|
| `kf_final_transaction` | Data transaksi (672.458 baris, 2020-2023) |
| `kf_kantor_cabang` | Data cabang, kota, provinsi, dan rating cabang |
| `kf_product` | Data produk dan kategori |
| `kf_inventory` | Data stok produk per cabang |

## Struktur Repository
```
├── README.md
└── sql/
    ├── 01_create_final_task_dataset.sql
    └── 02_validasi.sql
```

## Langkah Pengerjaan
1. Membuat project BigQuery `Rakamin_KF_Analytics` dan dataset `kimia_farma`.
2. Mengimpor 4 file CSV menjadi tabel BigQuery (nama tabel sama dengan nama file tanpa `.csv`).
3. Memeriksa kualitas data.
4. Membuat tabel analisa `final_task_dataset` (`sql/01_create_final_task_dataset.sql`).
5. Memvalidasi hasilnya (`sql/02_validasi.sql`).
6. Membuat dashboard di Looker Studio yang terhubung ke `final_task_dataset`.

## Proses Transformasi Data (Step by Step)

1. **Cek kualitas data.** Keempat tabel diperiksa: tidak ada nilai kosong, tidak ada duplikat `transaction_id`, dan semua `product_id` serta `branch_id` pada transaksi ada di tabel referensi. Harga di transaksi juga sama dengan harga di `kf_product`.
2. **Tentukan tabel dasar.** `kf_final_transaction` dipakai sebagai tabel utama karena satu baris mewakili satu transaksi.
3. **Gabungkan tabel referensi.** `kf_kantor_cabang` (via `branch_id`) menambahkan nama cabang, kota, provinsi, dan rating cabang. `kf_product` (via `product_id`) menambahkan nama produk.
4. **Hitung `persentase_gross_laba`** dengan `CASE WHEN` berdasarkan harga: 10% (<= Rp 50.000), 15% (<= Rp 100.000), 20% (<= Rp 300.000), 25% (<= Rp 500.000), dan 30% (> Rp 500.000).
5. **Hitung `nett_sales`** = `actual_price x (1 - discount_percentage)`.
6. **Hitung `nett_profit`** = `nett_sales x persentase_gross_laba`.
7. **Simpan hasilnya** sebagai tabel `final_task_dataset`, lalu divalidasi dan dipakai untuk dashboard.

## Alasan Menggunakan LEFT JOIN

Dalam analisis ini, tabel transaksi menjadi acuan utama, jadi setiap transaksi harus tetap muncul di hasil akhir. Saya memakai `LEFT JOIN` agar semua transaksi tetap terbawa meskipun data cabang atau produknya tidak ditemukan. Kalau memakai `INNER JOIN`, transaksi seperti itu bisa hilang begitu saja tanpa disadari dan angka penjualan jadi lebih kecil dari seharusnya.

Setelah dicek, semua kode cabang dan produk di transaksi cocok dengan tabel referensinya. Hasilnya tetap 672.458 baris, sama dengan jumlah transaksi awal, dan tidak ada `branch_name` atau `product_name` yang kosong.

## Validasi Perhitungan `nett_profit`

- **Jumlah baris:** 672.458, sama dengan tabel transaksi.
- **Join gagal:** 0 baris dengan `branch_name` atau `product_name` kosong.
- **Hitung manual** transaksi `TRX5844188`: harga Rp 118.700, diskon 5%.
  - `nett_sales` = 118.700 x 0,95 = **Rp 112.765**
  - harga di rentang > Rp 100.000 - 300.000, jadi laba **20%**
  - `nett_profit` = 112.765 x 0,20 = **Rp 22.553**
  - Hasil query sama dengan hitungan manual.
- **Total keseluruhan:** nett sales sekitar Rp 321,17 miliar dan nett profit sekitar Rp 91,21 miliar (sama dengan angka di dashboard).

## Kolom Tabel `final_task_dataset`
| Kolom | Keterangan |
|---|---|
| `transaction_id` | Kode ID transaksi |
| `date` | Tanggal transaksi |
| `branch_id`, `branch_name`, `kota`, `provinsi` | Informasi cabang |
| `rating_cabang` | Penilaian konsumen terhadap cabang |
| `customer_name` | Nama customer |
| `product_id`, `product_name` | Informasi produk |
| `actual_price` | Harga obat sebelum diskon |
| `discount_percentage` | Persentase diskon |
| `persentase_gross_laba` | Persentase laba berdasarkan tingkat harga |
| `nett_sales` | Harga setelah diskon |
| `nett_profit` | Keuntungan yang diperoleh Kimia Farma |
| `rating_transaksi` | Penilaian konsumen terhadap transaksi |

## Dashboard
Dashboard Looker Studio: https://datastudio.google.com/reporting/99712dc1-d587-4931-8493-8161c71e3c79

## Author
Nita Rahmawati
