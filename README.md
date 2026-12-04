# Kimia Farma Performance Analytics 2020-2023

Proyek ini merupakan hasil Final Task Rakamin Academy x Kimia Farma (Big Data Analytics, Project-Based Internship). Analisis dilakukan untuk melihat kinerja bisnis Kimia Farma sepanjang 2020-2023, dengan Google BigQuery untuk mengolah data dan Looker Studio untuk membuat dashboard.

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
├── images/
│   ├── dashboard.png
│   └── dashboard.pdf
└── sql/
    ├── 01_create_final_task_dataset.sql
    └── 02_validasi.sql
```

## Langkah Pengerjaan
1. Membuat project `Rakamin_KF_Analytics` dan dataset `kimia_farma` di BigQuery.
2. Mengimpor 4 file CSV menjadi tabel, dengan nama tabel sama seperti nama file tanpa `.csv`.
3. Memeriksa kualitas data sebelum dipakai.
4. Membuat tabel analisa `final_task_dataset` (`sql/01_create_final_task_dataset.sql`).
5. Memvalidasi hasilnya (`sql/02_validasi.sql`).
6. Membuat dashboard di Looker Studio yang terhubung ke `final_task_dataset`.

## Proses Transformasi Data

1. **Cek kualitas data.** Keempat tabel diperiksa lebih dulu. Hasilnya tidak ada nilai kosong dan tidak ada `transaction_id` yang dobel. Semua `product_id` dan `branch_id` di transaksi juga ada di tabel referensi, dan harga di transaksi sama dengan harga di `kf_product`.
2. **Tentukan tabel utama.** `kf_final_transaction` dijadikan dasar karena satu barisnya mewakili satu transaksi.
3. **Gabungkan tabel referensi.** Dari `kf_kantor_cabang` (lewat `branch_id`) diambil nama cabang, kota, provinsi, dan rating cabang. Dari `kf_product` (lewat `product_id`) diambil nama produk.
4. **Hitung `persentase_gross_laba`.** Perhitungan memakai `CASE WHEN` sesuai ketentuan: 10% untuk harga sampai Rp 50.000, 15% sampai Rp 100.000, 20% sampai Rp 300.000, 25% sampai Rp 500.000, dan 30% untuk harga di atas Rp 500.000.
5. **Hitung `nett_sales`**, yaitu harga setelah diskon: `actual_price x (1 - discount_percentage)`.
6. **Hitung `nett_profit`**, yaitu `nett_sales x persentase_gross_laba`.
7. **Simpan sebagai tabel `final_task_dataset`**, lalu divalidasi dan dipakai sebagai sumber data dashboard.

## Alasan Menggunakan LEFT JOIN

Dalam analisis ini, tabel transaksi adalah acuan utama, jadi setiap transaksi harus tetap muncul di hasil akhir. `LEFT JOIN` dipilih agar semua transaksi tetap terbawa walaupun data cabang atau produknya tidak ditemukan. Kalau memakai `INNER JOIN`, transaksi seperti itu bisa hilang tanpa disadari dan angka penjualan jadi lebih kecil dari yang sebenarnya.

Setelah dicek, semua kode cabang dan produk di transaksi cocok dengan tabel referensinya. Hasilnya tetap 672.458 baris, sama dengan jumlah transaksi awal, dan tidak ada `branch_name` atau `product_name` yang kosong.

## Validasi Perhitungan `nett_profit`

Untuk memastikan hitungannya benar, dilakukan beberapa pengecekan:

- **Jumlah baris:** 672.458, sama dengan tabel transaksi.
- **Join gagal:** tidak ada baris dengan `branch_name` atau `product_name` kosong.
- **Hitung manual** pada transaksi `TRX5844188` (harga Rp 118.700, diskon 5%):
  - `nett_sales` = 118.700 x 0,95 = **Rp 112.765**
  - harga berada di rentang Rp 100.000 - 300.000, jadi persentase laba **20%**
  - `nett_profit` = 112.765 x 0,20 = **Rp 22.553**
  - Hasil query sama dengan hitungan manual.
- **Total keseluruhan:** nett sales sekitar Rp 321,17 miliar dan nett profit sekitar Rp 91,21 miliar, sama dengan angka di dashboard.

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

Dashboard dibuat di Looker Studio dan terhubung ke tabel `final_task_dataset`.

![Dashboard Kimia Farma Performance Analytics](images/dashboard.png)

- Dashboard Looker Studio: https://datastudio.google.com/reporting/99712dc1-d587-4931-8493-8161c71e3c79
- [Unduh PDF dashboard](images/dashboard.pdf)

Catatan: tabel di BigQuery Sandbox memiliki masa berlaku, sehingga dashboard live bisa kosong setelah tabel kedaluwarsa. Screenshot dan PDF di atas menjadi dokumentasi hasil analisisnya.

## Author
Nita Rahmawati
