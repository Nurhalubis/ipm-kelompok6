# Connected, Educated, Developed?

**Pemodelan IPM 513 Kabupaten/Kota di Indonesia**

Tugas Infografis Analisis Statistika (STA2511) Paralel 2 · Kelompok 6 · Program Studi Magister Statistika dan Sains Data, Sekolah Sains Data, Matematika, dan Informatika (SSMI), IPB University

Dosen pengampu: Dr. Ir. Indahwati, M.Si. dan Dr. Farit Mochamad Afendi, S.Si., M.Si.

| Anggota | NIM |
|---|---|
| Nurhalimah | M0501261086 |
| Arthur Zefanya Lauale | M0501261052 |
| Rifdah Apriliani | M0501261030 |
| Meliawati | M0501261018 |

Tautan singkat: <https://ipb.link/ipm-kelompok6>

---

## Ringkasan

Penelitian ini memodelkan Indeks Pembangunan Manusia (IPM) 2025 pada 513 kabupaten/kota terhadap akses internet, sanitasi layak, dan pendidikan SMA ke atas dengan regresi linear berganda. Analisis dilengkapi uji interaksi, *dummy* wilayah pulau (Jawa sebagai rujukan) dan status kota, serta galat baku robust HC3.

| Pertanyaan | Jawaban |
|---|---|
| Seberapa kuat hubungan ketiga indikator dengan IPM? | Ketiganya berhubungan positif dan signifikan. Model aditif menjelaskan 84,3% keragaman IPM, dan 89,1% setelah wilayah dan status kota ditambahkan. Pada model akhir, pendidikan SMA ke atas menjadi prediktor terkuat. |
| Apakah hubungan internet dengan IPM berbeda menurut pendidikan atau sanitasi? | Belum cukup bukti: ketiga suku interaksi tidak signifikan setelah wilayah dan status kota dikendalikan. |
| Wilayah mana yang IPM-nya lebih tinggi atau lebih rendah setelah dikendalikan? | Seluruh wilayah di luar Jawa lebih rendah daripada Jawa, terbesar Papua (sekitar 6,5 poin). Residual terbesar dua arah terkonsentrasi di Papua. |

Hasil ini adalah asosiasi statistik, bukan hubungan sebab-akibat.

## Isi repositori

```
.
├── Analisis_IPM_Kelompok6.qmd                  kode analisis (Quarto + R)
├── Analisis_IPM_Kelompok6.html                 hasil render analisis
├── 20261023_Data_Kelompok_6_New_513kako.csv    data 513 kabupaten/kota
├── laporan/
│   └── Laporan_Analisis_IPM_Kelompok6_STA2511.pdf
└── infografis/
    ├── Infografis_IPM_Kelompok6_STA2511.pdf    infografis A3
    └── QR_ipb-link_ipm-kelompok6.png           kode QR ke repositori ini
```

## Data

Sumber: Badan Pusat Statistik (BPS), publikasi *Indeks Pembangunan Manusia 2025* dan *Survei Sosial Ekonomi Nasional (Susenas) Maret 2025*. Kabupaten Puncak (Papua Tengah) tidak tersedia pada sumber data.

| Kolom | Nama di kode | Keterangan |
|---|---|---|
| Provinsi | `prov` | Nama provinsi (38 provinsi) |
| Kode Kabupaten/Kota | `kode_kab_kot` | Kode wilayah BPS 4 digit |
| Kabupaten/Kota | `kab_kot` | Nama kabupaten/kota (415 kabupaten, 98 kota) |
| IPM (Y) | `Y` | Indeks Pembangunan Manusia 2025 |
| X1 | `X1` | % penduduk berumur 5 tahun ke atas yang mengakses internet dalam tiga bulan terakhir |
| X2 | `X2` | % rumah tangga yang memiliki akses terhadap sanitasi layak |
| X3 | `X3` | % penduduk berumur 25 tahun ke atas dengan pendidikan minimal SMA/sederajat |

## Cara menjalankan analisis

1. Unduh repositori ini (tombol **Code → Download ZIP**) lalu ekstrak.
2. Buka `Analisis_IPM_Kelompok6.qmd` di RStudio. File CSV harus berada di folder yang sama dengan qmd.
3. Pasang paket bila belum ada:
   ```r
   install.packages(c("car", "lmtest", "sandwich", "dplyr", "ggplot2", "sf", "knitr"))
   ```
4. Klik **Render**. Saat pertama dijalankan, batas wilayah untuk peta diunduh otomatis dari [Indonesia-Geojson-2026](https://github.com/mashadinoor/Indonesia-Geojson-2026) (lisensi MIT) ke folder `peta/`, jadi perlu koneksi internet.
