# Analisis UX LangkahKu: PRD Saja vs PRD + UX Skill

Dokumen UX membantu aplikasi terlihat lebih dapat dipercaya dan memudahkan sebagian responden memahami penyebab perbedaan angka. Namun, Versi 2 belum menyelesaikan masalah utamanya: dua dari empat responden mengira total langkah adalah penjumlahan HP dan jam. Perbaikan paling penting adalah menyatakan dengan jelas bahwa aplikasi memakai **satu hitungan tertinggi, bukan penjumlahan**.

Analisis ini memakai [hasil kuesioner empat responden](ANALISIS-KUESIONER.md) dan pemeriksaan kedua aplikasi. Penyebab yang disebut di bawah adalah dugaan dari tampilan aplikasi, karena responden tidak diwawancarai.

![Perbandingan tampilan kedua versi](https://raw.githubusercontent.com/liytio/langkahku-exp-b/main/docs/perbandingan-a-b.png)

## Masalah yang ingin diselesaikan

Pengguna bingung karena angka langkah di jam berbeda dengan angka di aplikasi. Pada data uji, HP mencatat 2.650 langkah dan jam 1.980 langkah. Aplikasi yang baik seharusnya membuat pengguna dapat menjawab tiga hal: angka mana yang dipakai, dari mana asalnya, dan mengapa berbeda.

## Temuan

### 1. Versi 2 lebih dipercaya

Keempat responden memilih angka Versi 2 sebagai yang lebih dipercaya. Rata-rata nilai kepercayaannya 4,25, dibandingkan 3,75 di Versi 1. Alasan mereka terutama soal kesan tampilan: "lebih terlihat reliable" dan "lebih meyakinkan".

Versi 2 menampilkan label "dari HP", waktu pembaruan, dan peringatan selisih 670 langkah. Versi 1 hanya menampilkan angka tanpa keterangan. Nilai 4,25 melewati target PRD (minimal 4 dari 5), tetapi respondennya terlalu sedikit untuk menyatakan target itu sudah tercapai.

### 2. Versi 2 membuat sebagian orang salah memahami asal angka

Ini temuan terpenting. Di Versi 1, keempat responden menjawab dengan benar bahwa total berasal dari HP. Di Versi 2 hanya dua yang benar, dan dua lainnya menjawab penjumlahan HP dan jam.

Di Versi 1, total 2.650 sama persis dengan angka di baris HP, sehingga mudah dicocokkan. Di Versi 2 ada beberapa elemen yang dapat memberi kesan penjumlahan:

| Elemen di Versi 2 | Kesan yang mungkin muncul | Asal elemen |
|---|---|---|
| Bar dua warna di bawah total (bagian jam + bagian HP) | Total tersusun dari jam ditambah HP | Penyempurnaan tampilan di versi 1.1.0, tidak diminta dokumen UX |
| Tulisan "gabungan HP + jam" di layar Bagikan | Kedua angka digabung | Ditentukan di INTERACTION-SPEC untuk teks yang dibagikan; UX-SPEC S6 juga mewajibkan kalimat "sudah termasuk langkah dari HP dan jam" |
| Penanda "+670 dari HP" | HP menambah angka jam | Pratinjau jam sesuai dokumen UX |

Aturan yang benar, "memakai hitungan tertinggi", tertulis di layar Sumber Data, yang harus dibuka lebih dahulu.

**Kepercayaan tidak sama dengan pemahaman.** R4 memberi nilai kepercayaan 5, tetapi salah menjawab asal angkanya. Tampilan yang meyakinkan dapat membuat orang percaya pada pemahaman yang keliru.

### 3. Penjelasan penyebab mulai membantu

Di Versi 1 tidak ada responden yang dapat menjelaskan penyebab perbedaan angka. Di Versi 2 satu orang menjawab tepat, yaitu "Hp tetap menghitung meski jam dilepas". Kalimat ini mirip dengan penjelasan di aplikasi.

Tiga responden lain tetap memberi jawaban umum, walaupun ada tombol "Kenapa beda?" di Beranda. Penjelasannya kemungkinan tidak dibuka atau tidak terbaca.

### 4. Target lebih mudah ditemukan, tetapi belum bebas kebingungan

Dua responden mengeluhkan letak target yang terlalu bawah di Versi 1. Formulirnya memang berada di bagian akhir halaman. Di Versi 2, tombol "Ubah target" ada di Beranda dan keluhan itu tidak muncul lagi.

Meski begitu, jumlah orang yang sempat bingung tetap dua di setiap versi. R4 menjadi lancar, sedangkan R2 justru bingung di Versi 2.

### 5. Versi 2 lebih membantu, tetapi lebih banyak yang harus dipelajari

Versi 1 hanya satu halaman, sedangkan Versi 2 memiliki tujuh layar dan empat tab. Ini sejalan dengan jawaban SUS: kebutuhan akan bantuan orang lain turun dari 3,00 menjadi 1,75, tetapi perasaan harus belajar dahulu naik dari 1,25 menjadi 2,25. R2 juga menulis "agak bingung sedikit sebelum paham". Kemudahan dipahami akhirnya seri, dua banding dua.

## Rekomendasi

| Prioritas | Perbaikan untuk Versi 2 | Dasar |
|---|---|---|
| 1 | Tulis di bawah total: "Diambil dari HP, hitungan tertinggi. Tidak dijumlahkan dengan jam." | Temuan 2 |
| 1 | Ganti "gabungan HP + jam" di layar Bagikan menjadi "dihitung dari HP", lalu perbarui INTERACTION-SPEC, UX-SPEC S6, dan AC-08 | Temuan 2 |
| 1 | Ganti bar dua warna dengan dua bar terpisah, seperti di layar Sumber Data | Temuan 2 |
| 2 | Tampilkan satu kalimat penyebab langsung di kartu peringatan: "HP tetap menghitung saat jam dilepas." | Temuan 3 |
| 2 | Kurangi informasi di Beranda, dan pindahkan rincian ke layar Sumber Data | Temuan 5 |
| 3 | Tambahkan mode gelap | Permintaan R1 |

Perbaikan ini belum diterapkan agar aplikasi yang dinilai tetap sama dengan aplikasi yang diuji.

## Kesimpulan eksperimen

1. **PRD saja sudah cukup untuk aplikasi yang berfungsi.** Versi 1 mendapat SUS 74,4 dan semua tugas target berhasil diselesaikan.
2. **Dokumen UX menambah hal yang tidak diminta PRD**, seperti label sumber, peringatan selisih, dan penjelasan penyebab. Versi dengan tambahan ini lebih dipercaya.
3. **Kualitas hasil bergantung pada kualitas dokumennya.** Istilah "gabungan" di spesifikasi ikut masuk ke aplikasi, padahal tidak sesuai dengan aturan datanya.
4. **Pengujian dengan pengguna tetap diperlukan.** Versi 2 lolos pemeriksaan teknis, tetapi salah paham soal penjumlahan baru terlihat setelah dicoba orang lain.

## Keterbatasan

- Respondennya empat orang, dan semuanya mencoba Versi 1 lebih dahulu. Sebagian keunggulan Versi 2 dapat berasal dari pembiasaan.
- Versi 2 mendapat penyempurnaan tampilan setelah rilis awal, jadi perbedaan hasil tidak sepenuhnya berasal dari dokumen UX.
- Pengujian berikutnya sebaiknya melibatkan pengguna smartwatch aktif, menukar urutan versi, dan mengamati langsung bagian yang dibuka responden.
