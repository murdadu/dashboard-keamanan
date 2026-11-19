# Dashboard Pemantauan Keamanan Informasi

Halaman web untuk menampilkan dashboard pemantauan hasil deteksi **serangan jaringan** (LOIC dan Slowloris) dan **malware pada berkas PDF**. Dashboard disusun di Microsoft Power BI dan disematkan ke halaman ini melalui Publish to web.

**Demo:** https://dashboard-keamanan.vercel.app

## Isi dashboard

| Halaman | Isi |
|---|---|
| Ringkasan | Total kejadian, kejadian berbahaya dan wajar, rata-rata nilai keyakinan, komposisi kelas ancaman, kejadian per domain, tren menurut waktu |
| Keamanan Jaringan | Kejadian LOIC, Slowloris, dan lalu lintas wajar, tren per jam, sebaran nilai keyakinan, rincian kejadian |
| Keamanan Berkas PDF | Berkas dianalisis, wajar, dan berbahaya, komposisi hasil klasifikasi, rincian berkas |
| Performa Model | Accuracy, precision, recall, F1-score, matriks konfusi, kurva pembelajaran, bobot fitur, perbandingan fitur asli dengan PCA |

Setiap halaman dilengkapi penyaring dan interaksi antarvisual: klik satu bagian grafik untuk menyaring visual lain pada halaman yang sama.

## Alur data

```
Berkas luaran model (9 CSV + 1 JSON)
        │  ETL Python lima tahap + pemeriksaan kualitas data titik 1
        ▼
Data mart SQL Server (star schema: 1 fakta, 5 dimensi, 5 referensi)
        │  pemeriksaan kualitas data titik 2
        ▼
6 analytical views
        │  Power BI Desktop (mode Import)
        ▼
Power BI Service ──► Publish to web ──► index.html (repositori ini) ──► Vercel
```

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `index.html` | Halaman web statis bergaya panel admin: menu halaman di sisi kiri, satu iframe berisi laporan Power BI, tombol Muat ulang dan Layar penuh, serta panduan penggunaan |

Halaman ini tidak memakai framework, pustaka grafik, maupun backend. Seluruh angka berasal dari laporan Power BI di dalam iframe.

## Pengaturan

Bagian pengaturan berada di bawah berkas `index.html`:

```js
var KODE_HALAMAN = ["...", "...", "...", "..."]; // kode keempat halaman laporan (pageName)
var TANGGAL_PEMBARUAN = "20 November 2026";     // tanggal data terakhir disegarkan
var TINGGI_BILAH_PBI = 76;                       // tinggi bilah bawaan Power BI yang disembunyikan
```

Tautan laporan dipasang pada atribut `src` elemen iframe.

## Memperbarui data

1. Jalankan ulang alur ETL dan muat hasilnya ke SQL Server.
2. Di Power BI Desktop, klik **Refresh** lalu **Publish** dan pilih **Replace**.
3. Ubah `TANGGAL_PEMBARUAN` pada `index.html`, lalu commit. Vercel menayangkan ulang secara otomatis.

## Teknologi

Python (Pandas, NumPy) · Microsoft SQL Server 2022 Express · Microsoft Power BI · HTML, CSS, JavaScript · Vercel

## Penyusun

**Javier Elian Putra Karjadi** (825220131)
Program Studi Sistem Informasi, Fakultas Teknologi Informasi, Universitas Tarumanagara

Dibuat sebagai bagian dari skripsi *Perancangan Dashboard Pemantauan Keamanan Informasi Berbasis Power BI untuk Hasil Deteksi Serangan Jaringan dan Malware PDF*.

> Data yang ditampilkan adalah hasil deteksi pada himpunan data penelitian, bukan data operasional organisasi mana pun.
