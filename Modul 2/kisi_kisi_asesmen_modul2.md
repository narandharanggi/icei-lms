# Kisi-Kisi & Panduan Pengampu — Asesmen Modul 2 (Multiple Choice)

Terakhir diperbarui: 3 Desember 2026 (Asia/Jakarta).  
Bagian dari: **Silabus Microcredential — Pengembangan Game Edukatif Berbasis GDevelop (5 Modul)**.  
Rujukan materi utama: [materi_modul2.md](materi_modul2.md) & [capaian_modul2.html](capaian_modul2.html).

> **Revisi 3 Desember 2026:** cakupan Modul 2 dipusatkan pada dasar merakit *EcoSort*. Soal tentang *Tilemap*, *2D Light*, *Custom Points*, poligon cembung, *pixel art*, *BBText*, *Bitmap Text*, *Slider*, *Resource Bar*, dan *Text Input* dihapus dan diganti soal yang selaras dengan materi baru. Versi lama tersimpan di folder `_arsip_pra_revisi_2026-12-03/`.

---

## 1. Ketentuan Asesmen Modul 2

Sesuai skema resmi **"1 Proyek Berjalan + Kuis Auto-Graded"** (disahkan pengguna, 27 November 2026):

| Komponen | Berkas Siap Pakai LMS | Bentuk & Cakupan | Status Penilaian LMS |
| :--- | :--- | :--- | :--- |
| **Kuis Sumatif Modul 2** | [kuis_modul2.txt](kuis_modul2.txt) | 25 soal pilihan ganda (*Simple Editor Markdown / OLX* Open edX), level C1–C3 (dikalibrasi ulang 4 Desember 2026) | **Graded (10%)** — satu-satunya asesmen berbobot Modul 2 |
| **Praktikum *EcoSort 2D*** | [materi_modul2_sub4_ecosort.html](materi_modul2_sub4_ecosort.html) & [penutup_modul2.html](penutup_modul2.html) | Merakit panggung *EcoSort* dan memeriksanya dengan ceklis mandiri | **Ungraded (*self-check*)** — proyek yang sama dilanjutkan di Modul 3–4 dan dinilai pada **Proyek Akhir Modul 5** |

### Rekomendasi Pengaturan di Open edX Studio
* **Impor Soal**: salin seluruh isi [kuis_modul2.txt](kuis_modul2.txt) ke komponen *Multiple Choice* (Simple Editor Markdown) pada Subsection *Asesmen* Modul 2.
* **Konfigurasi Disarankan**: `Max Attempts = 2`, `Show Answer = Finished` (atau `Attempted`), bobot mengikuti skema *Grading* kursus (Kuis Modul 2 = 10%).
* **Catatan Berkas Lama**: `kuis_bagian2.txt`, `diskusi_bagian2_sub1.txt`, dan `diskusi_bagian2_akhir.txt` berasal dari struktur silabus lama (3 Bagian). Untuk struktur 5 Modul, gunakan **[kuis_modul2.txt](kuis_modul2.txt)**.

---

## 2. Kisi-Kisi Kuis Sumatif Modul 2 (25 Soal)

### Distribusi Soal per Unit & Sebaran Kunci
* **Unit 2.1 (GDevelop, Akun, Proyek, Scene, Ruang Kerja, & Lapisan)**: 9 soal (No. 1–9)
* **Unit 2.2 (Objek Arena: *Sprite*, *Tiled Sprite*, *Particle Emitter*)**: 6 soal (No. 10–15)
* **Unit 2.3 (Papan Skor, Petunjuk, & Tombol: *Text* dan *Panel Sprite*)**: 5 soal (No. 16–20)
* **Unit 2.4 (Praktikum *EcoSort 2D* & Kendala Terpadu)**: 5 soal (No. 21–25)
* **Sebaran Kunci Jawaban**: A = 6 | B = 6 | C = 7 | D = 6
* **Sebaran Level Kognitif (Taksonomi Bloom revisi)**: C1 = 2 (No. 19, 20) | C2 = 12 | C3 = 11 — selaras dengan capaian Modul 2 yang seluruhnya berlevel **C3 (menerapkan)**.
* **Catatan Kalibrasi (4 Desember 2026)**: Label lama C4 pada No. 7, 11, 13, 18, 22, dan 25 diturunkan karena soal tersebut menyebutkan penyebabnya di batang soal atau cukup menerapkan satu aturan (C2–C3), bukan menguraikan penyebab dari gejala (C4). Label No. 9, 17, 19, 20, dan 24 juga disesuaikan: soal yang menanyakan rekomendasi modul secara langsung = C1, alasan = C2, memilih tindakan untuk situasi baru = C3. Isi soal dan kunci tidak berubah.

### Capaian Pembelajaran (CP) Modul 2
* **CP 01** Menyiapkan GDevelop 5 dan akun.
* **CP 02** Membuat dan mengatur proyek (folder aset, 1280 × 720, tiga *scene*).
* **CP 03** Menata ruang kerja dan tiga lapisan (*Object* vs. *Instance*, lapisan vs. *Z-Order*).
* **CP 04** Membuat objek arena *EcoSort* (*Sprite* beranimasi, area sentuh, *Tiled Sprite*, efek kilau).
* **CP 05** Merakit papan skor dan tombol (*Text*, *Panel Sprite*, tombol papan + label).
* **CP 06** Merakit panggung *EcoSort 2D* terverifikasi *Preview*.

### Tabel Master Kisi-Kisi, Kunci Jawaban, & Pembahasan Singkat

| No. | Unit | Capaian | Level | Topik / Indikator Uji | Kunci | Pembahasan Ringkas |
| :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **1** | 2.1 | CP 01 | C3 | Memilih aplikasi web `editor.gdevelop.io` untuk lab tanpa hak instalasi | **C** | Aplikasi web berjalan di peramban tanpa perlu dipasang. |
| **2** | 2.1 | CP 02 | C2 | Folder `assets/` untuk mencegah tautan berkas putus | **A** | Berkas yang dipindah di luar GDevelop memutus tautan; satu folder proyek mencegahnya. |
| **3** | 2.1 | CP 02 | C2 | *Resize mode* *No changes to the game size* | **D** | Menjaga perbandingan 1280 × 720 tetap utuh tanpa gambar melar. |
| **4** | 2.1 | CP 01 | C2 | Alasan membuat akun GDevelop sejak awal | **B** | Akun diperlukan untuk publikasi ke `gd.games` (Modul 5) dan penyimpanan *cloud*. |
| **5** | 2.1 | CP 02 | C3 | *Set as start scene* untuk halaman pembuka | **A** | *Start scene* menentukan halaman yang dibuka pertama kali. |
| **6** | 2.1 | CP 03 | C2 | *Object* (cetakan) vs. *Instance* (salinan) | **C** | Menghapus salinan di kanvas tidak menghapus cetakan di *Objects Panel*. |
| **7** | 2.1 | CP 03 | C3 | Lapisan lebih kuat daripada *Z-Order* | **D** | Objek di `UILayer` selalu di depan `BaseLayer` berapa pun *Z-Order*-nya. |
| **8** | 2.1 | CP 01 | C2 | Alasan memakai antarmuka berbahasa Inggris | **B** | Nama menu di modul cocok persis dengan tampilan berbahasa Inggris. |
| **9** | 2.1 | CP 03 | C2 | Aturan penamaan objek (tanpa spasi, deskriptif) | **D** | Nama konsisten akan diketik ulang di aturan Modul 3–4. |
| **10** | 2.2 | CP 04 | C3 | Kotak *Loop* untuk animasi reaksi sekali | **A** | Animasi sekali tampil tidak dicentang *Loop*. |
| **11** | 2.2 | CP 04 | C2 | Nama animasi harus persis (`Terbuka` vs. `terbuka`) | **C** | Perintah ganti animasi mencocokkan nama secara persis, termasuk huruf kapital. |
| **12** | 2.2 | CP 04 | C2 | Satu objek `ItemSampah` dengan tiga animasi | **A** | Cukup satu nama objek dalam aturan; jenis dibedakan lewat animasi. |
| **13** | 2.2 | CP 04 | C3 | Merapikan *collision mask* tong | **B** | *Use a custom collision mask* lalu seret titik sudut agar pas badan tong. |
| **14** | 2.2 | CP 04 | C3 | *Tiled Sprite* untuk lantai panjang | **B** | Mengulang ubin tanah (64 × 128 px) tanpa melar. |
| **15** | 2.2 | CP 04 | C2 | Arti *Tank* = 30 dan *Flow* = -1 | **D** | 30 partikel disemburkan sekaligus (*Flow* -1 = semua partikel sekaligus), lalu berhenti. |
| **16** | 2.3 | CP 05 | C2 | Tiga aturan UI ramah siswa | **C** | Informasi terbaca seketika dan tidak terpotong tepi layar. |
| **17** | 2.3 | CP 05 | C3 | Objek *Text* untuk skor yang berubah otomatis | **A** | `TextScore` di `UILayer` diubah oleh aturan Modul 3–4. |
| **18** | 2.3 | CP 05 | C3 | Sudut `PanelHUD` melar karena margin masih 0 | **C** | Margin diisi 16 sesuai tebal sudut gambar. |
| **19** | 2.3 | CP 05 | C1 | Tombol = *Panel Sprite* `BtnMulai` + *Text* `TextMulai` | **D** | Label di depan papan dengan *Z-Order* lebih besar. |
| **20** | 2.3 | CP 05 | C1 | Ukuran tombol sentuh minimal 48 × 48 px | **B** | Mencegah salah sentuh pada layar tablet. |
| **21** | 2.4 | CP 06 | C3 | Membaca koordinat `LantaiTanah` (Y = 620) | **C** | (0, 0) di kiri atas; Y makin besar makin ke bawah. |
| **22** | 2.4 | CP 06 | C2 | Urutan tiga lapisan & alasan mengunci `BackgroundLayer` | **B** | `UILayer` > `BaseLayer` > `BackgroundLayer` (terkunci). |
| **23** | 2.4 | CP 03 | C3 | *Base layer* bawaan = `BaseLayer` di modul | **D** | Tidak perlu membuat `BaseLayer`; cukup tambah `UILayer` dan `BackgroundLayer`. |
| **24** | 2.4 | CP 06 | C2 | Alasan `GameplayScene` jadi *start scene* saat praktikum | **A** | Pengujian lebih cepat; dipindah ke `MenuScene` pada Modul 4. |
| **25** | 2.4 | CP 06 | C3 | Menghapus salinan `EfekBenar` tanpa menghapus objeknya | **C** | Hapus *instance* saja; objek tetap di *Objects Panel* untuk Modul 3. |
