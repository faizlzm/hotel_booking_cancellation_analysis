# Hotel Booking Cancellation Analysis

Analisis 83.293 reservasi hotel (kedatangan Juli 2017 – Agustus 2019) dengan Python untuk memahami karakteristik yang berkaitan dengan pembatalan, memperkirakan nilai booking yang tidak terealisasi, dan menyusun tindakan pengelolaan reservasi yang layak diuji.

## Daftar Isi

- [Latar Belakang](#latar-belakang)
- [Problem Statement](#problem-statement)
- [Struktur Repositori](#struktur-repositori)
- [Dataset](#dataset)
- [Metodologi](#metodologi)
- [Temuan Utama](#temuan-utama)
- [Rekomendasi](#rekomendasi)
- [Keterbatasan](#keterbatasan)
- [Cara Menjalankan](#cara-menjalankan)
- [Penulis](#penulis)

---

## Latar Belakang

Pembatalan reservasi memengaruhi pengelolaan kapasitas kamar, perencanaan permintaan, dan potensi pendapatan hotel. Karena penyebab dan polanya berbeda antar saluran pemesanan, hotel perlu tahu booking seperti apa yang paling sering batal sebelum menentukan kebijakan.

## Problem Statement

> Karakteristik apa yang berkaitan dengan pembatalan reservasi, dan bagaimana perusahaan menentukan tindakan pengelolaan reservasi yang tepat?

## Struktur Repositori

```text
hotel_booking_cancellation_analysis/
├── main.ipynb                     # Data understanding, cleaning, eksplorasi, dan analisis utama
├── train.csv                      # Dataset mentah (83.293 baris, 33 kolom)
├── deskripsi data.txt             # Kamus data
├── User Interview Project DA.pdf  # Laporan presentasi (18 slide)
├── Analisis_Pembatalan_Hotel.pbip # Project Power BI (lihat Keterbatasan)
└── README.md
```

## Dataset

- **Jumlah baris:** 83.293 reservasi (satu baris per reservasi, `bookingID` unik 1–83.293)
- **Jumlah kolom:** 33
- **Cakupan:** 64 hotel dan 165 negara asal tamu
- **Variabel target:** `is_canceled` (1 = `Canceled` atau `No-Show`, 0 = `Check-Out`)

| Kelompok | Kolom |
| --- | --- |
| Pemesanan | `hotel`, `lead_time`, `deposit_type`, `market_segment`, `distribution_channel`, `agent`, `company`, `booking_changes`, `days_in_waiting_list` |
| Kedatangan dan menginap | `arrival_date_year`, `arrival_date_month`, `arrival_date_week_number`, `arrival_date_day_of_month`, `stays_in_weekend_nights`, `stays_in_week_nights` |
| Tamu | `adults`, `children`, `babies`, `country`, `is_repeated_guest`, `previous_cancellations`, `previous_bookings_not_canceled`, `customer_type`, `total_of_special_requests` |
| Kamar dan harga | `meal`, `reserved_room_type`, `assigned_room_type`, `adr`, `required_car_parking_spaces` |
| Hasil akhir | `is_canceled`, `reservation_status`, `reservation_status_date` |

> Kolom `hotel` pada data berisi **nama hotel** (64 nilai), bukan tipe hotel seperti tertulis di `deskripsi data.txt`. Sumber dataset tidak dicantumkan di repositori.

## Metodologi

### 1. Data Cleaning

| Masalah | Temuan | Tindakan |
| --- | --- | --- |
| Tipe data | `reservation_status_date` berupa teks; `agent` dan `company` berupa angka padahal kode | Tanggal dikonversi ke datetime; `agent` dan `company` menjadi kategori; `children` menjadi integer nullable |
| Spasi berlebih | 5.240 nilai `hotel` memiliki spasi di akhir | `strip` (jumlah hotel tetap 64) |
| Missing value | `company` 78.559 (94,3%), `agent` 11.404 (13,7%), `country` 346 (0,4%), `children` 3 | **Dipertahankan**, tanpa imputasi, karena nilai pengganti tidak dapat dipastikan |
| Duplikasi | 0 baris duplikat | Tidak perlu penanganan |
| Nilai tidak valid secara konteks | Tamu = 0 (127), malam = 0 (497), ADR = 0 (1.388) | **Dihapus 1.413 booking** (kondisi yang tumpang tindih dihitung sekali) |
| Tanggal kedatangan tidak valid | 65 booking bertanggal 29 Februari 2018 (bukan tahun kabisat) | **Dihapus** |
| Nilai ekstrem (IQR) | Tampak pada lead time, ADR, dan lainnya | **Dipertahankan** karena belum ada batas bisnis yang membuktikan kesalahan |
| Kategori `Undefined` | Ada pada beberapa kolom | Dipertahankan sebagai kategori, tidak disamakan dengan missing |
| Kebocoran target | `reservation_status` menentukan `is_canceled` secara langsung | Hanya dipakai sebagai outcome, bukan fitur prediksi |

Hasil: **83.293 → 81.880 → 81.815 baris** (kedatangan 1 Juli 2017 – 31 Agustus 2019).

### 2. Feature Engineering

| Kolom | Rumus |
| --- | --- |
| `total_nights` | `stays_in_weekend_nights + stays_in_week_nights` |
| `total_guests` | `adults + children + babies` (tetap kosong jika ada komponen yang tidak diketahui) |
| `estimated_booking_value` | `adr × total_nights` (estimasi, bukan pendapatan aktual) |
| `lead_time_bucket` | 0–7, 8–30, 31–90, 91–180, 181–365, 366+ hari |

### 3. Eksplorasi dan Analisis

Distribusi univariat, tingkat pembatalan per fitur (bivariat), korelasi numerik, interaksi segmen pasar × tipe deposit, estimasi nilai booking per status, lalu analisis utama dalam lima bagian: skala masalah, perilaku booking, profil tamu, musim dan harga, serta kanal. Kelompok dengan kurang dari 30 atau 100 booking ditandai agar tidak ditafsirkan berlebihan.

## Temuan Utama

> Angka dicocokkan ulang dengan menjalankan ulang pembersihan dan analisis dari `train.csv`. Selisih kecil dengan laporan dijelaskan di [Keterbatasan](#keterbatasan).

### 1. 37,4% booking tidak terealisasi

| Hasil booking | Jumlah | Porsi | Estimasi nilai |
| --- | ---: | ---: | ---: |
| Check-Out | 51.206 | 62,59% | 18,17 juta |
| Canceled | 29.770 | 36,39% | 11,33 juta |
| No-Show | 839 | 1,03% | 0,32 juta |

Canceled dan No-Show bersama-sama menyumbang **37,41%** booking dengan estimasi nilai **11,65 juta** (satuan ADR pada data; mata uang tidak dinyatakan).

### 2. Semakin jauh waktu pemesanan, semakin tinggi pembatalan

| Lead time | Booking | Tingkat pembatalan |
| --- | ---: | ---: |
| 0–7 hari | 12.922 | 9,85% |
| 8–30 hari | 12.971 | 27,87% |
| 31–90 hari | 20.506 | 37,86% |
| 91–180 hari | 18.371 | 44,83% |
| 181–365 hari | 14.846 | 55,44% |
| 366+ hari | 2.199 | **67,80%** |

Booking 366+ hari berisiko sekitar **6,9 kali** booking 0–7 hari.

### 3. Deposit Non Refund hampir selalu batal, tetapi No Deposit menyumbang volume terbesar

| Tipe deposit | Booking | Tingkat pembatalan | Porsi dari seluruh pembatalan |
| --- | ---: | ---: | ---: |
| No Deposit | 71.523 | 28,62% | 66,88% |
| Non Refund | 10.182 | 99,32% | 33,04% |
| Refundable | 110 | 21,82% | 0,08% |

### 4. Segmen dan kanal

| Market segment | Booking | Tingkat pembatalan |
| --- | ---: | ---: |
| Groups | 13.600 | **61,40%** |
| Online TA | 39.147 | 36,87% |
| Offline TA/TO | 16.660 | 34,54% |
| Corporate | 3.644 | 19,26% |
| Direct | 8.569 | 15,47% |

Kanal **TA/TO** menguasai **82,6%** volume dengan tingkat pembatalan 41,18%, jauh di atas Direct (17,95%) dan Corporate (22,61%).

### 5. Profil tamu

- **Tamu berulang** membatalkan 11,67% (2.142 booking, hanya 2,6% dari data), sedangkan tamu baru 38,10%.
- **Tanpa permintaan khusus:** 48,25% batal (48.139 booking). Dengan 1 permintaan atau lebih, kisarannya turun menjadi 22,13% hingga 6,25% pada 5 permintaan (kelompok terakhir hanya 32 booking).
- **Customer type:** Transient 41,29%, Contract 30,74%, Transient-Party 25,32%, Group 8,09%.

### 6. Musim

Tingkat pembatalan tertinggi untuk kedatangan Juni (41,38%), April (41,16%), dan Mei (40,24%), terendah Januari (31,28%). Volume booking terbanyak jatuh pada Agustus (9.510 booking), tetapi cakupan data per tahun tidak lengkap (lihat Keterbatasan).

## Rekomendasi

1. **Konfirmasi ulang untuk booking jauh hari.** Uji konfirmasi ulang pada 90, 60, dan 30 hari sebelum kedatangan bagi reservasi yang masih aktif, terutama lead time di atas 180 hari.
2. **Optimalkan segmen dan kanal.** Evaluasi tenggat konfirmasi untuk reservasi grup, serta peluang mendorong Direct Booking berdasarkan konversi dan biaya kanal. Audit pencatatan deposit sebelum mengubah kebijakan Non Refund.
3. **Tingkatkan loyalitas dan komunikasi pra-kedatangan.** Uji program loyalitas bagi tamu berulang dan komunikasi sebelum kedatangan untuk booking tanpa permintaan khusus.

Semua rekomendasi diposisikan sebagai hipotesis untuk diuji (misalnya A/B test), bukan dampak yang sudah terbukti.

## Cara Menjalankan

1. Clone repositori:

   ```bash
   git clone https://github.com/faizlzm/hotel_booking_cancellation_analysis.git
   cd hotel_booking_cancellation_analysis
   ```

2. Pasang dependensi:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Buka `main.ipynb` dan jalankan seluruh sel. Notebook membaca `train.csv` dari folder yang sama dan menyimpan data hasil cleaning di `df_clean`.
4. Baca ringkasan lengkap di `User Interview Project DA.pdf`.

## Penulis

**Ahmad Faiz Ali Azmi**
Lulusan Teknik Informatika, Universitas Brawijaya. Peserta Offline Bootcamp Data Analyst Batch 4 di dibimbing.id.

GitHub: [@faizlzm](https://github.com/faizlzm)
