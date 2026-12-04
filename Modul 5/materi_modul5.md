# Materi Modul 5: Playtesting, Publikasi Web Instan, & Evaluasi Hasil Belajar

**Microcredential:** Pengembangan Game Edukatif Berbasis GDevelop  
**Versi Kurikulum:** 5 Modul Ramah Non-IT (Studi Kasus Berkesinambungan: *EcoSort 2D*)  
**Asesmen Berbobot Modul 5:** **Proyek Akhir (Capstone Tunggal)** berupa pengunggahan **1 tautan game siap main di gd.games** (Jalur Adaptasi *EcoSort* atau Jalur Mandiri) disertai **GDD final (revisi Tugas 1)** dan **1 lembar evaluasi kelas singkat**.

*(Revisi 4 Desember 2026: Unit 5.3 lama "Analitik Game Dashboard & Evaluasi" dihapus karena analitik rinci GDevelop memerlukan langganan berbayar; panduan lembar evaluasi dipindah ke Proyek Akhir; praktikum EcoSort menjadi Unit 5.3; label publikasi disamakan dengan wiki GDevelop.)*

---

## Ringkasan Modul 5

- **Tujuan Modul:** Peserta mampu melakukan uji coba (*playtesting*) dan penyeimbangan tingkat kesulitan (*balancing*) secara praktis, menerbitkan game edukatif ke **gd.games** dengan akun GDevelop gratis agar langsung bisa dimainkan siswa di ponsel maupun laptop tanpa instalasi, serta menyusun lembar evaluasi hasil belajar satu halaman.
- **Struktur 3 Unit + Proyek Akhir:**
  1. **Unit 5.1:** *Playtesting* & *Balancing* Ringan untuk Game Edukatif
  2. **Unit 5.2:** Akun, Identitas Game, & Publikasi ke **gd.games**
  3. **Unit 5.3:** Praktikum Finalisasi, Publikasi, & Adaptasi *EcoSort 2D*
  4. **Proyek Akhir (Capstone):** 2 Jalur Produk, Panduan Lembar Evaluasi Kelas, & Rubrik Skala 100

---

## Bagian A (Unit 5.1): Playtesting & Balancing Ringan untuk Game Edukatif

### 1. Siklus Desain Berulang 3 Langkah
1. **Amati (*Playtest*):** tekan **Preview** dan minta 1–2 rekan guru atau siswa mencoba satu babak penuh selama sekitar 3 menit, tanpa dibantu menjelaskan cara mainnya.
2. **Catat (*Diagnose*):** tulis 2–3 hal paling mengganggu (sampah terlalu cepat, huruf terlalu kecil, musik terlalu keras).
3. **Sesuaikan (*Balance*):** ubah angka sedikit demi sedikit, misalnya gaya jatuh dari `Y: 60` ke `Y: 45` atau jeda kemunculan dari `3` ke `4` detik, lalu uji lagi.

### 2. Empat Hal yang Diamati Saat *Playtesting*
- **Kejelasan Aturan (30 Detik Pertama):** apakah pemain langsung paham hanya dari `MenuScene`, petunjuk, dan warna tong?
- **Keterbacaan:** apakah tulisan petunjuk, skor, dan tombol mudah dibaca di ponsel maupun proyektor?
- **Tingkat Kesulitan (*Flow*):** apakah siswa sempat berpikir sebelum sampah menyentuh tanah? Terlalu lambat membosankan; terlalu cepat membuat panik.
- **Bebas Bug:** skor tidak loncat ganda, pesan tidak berkedip berulang, `GameOverScene` muncul tepat waktu, dan **Main Lagi** mereset skor/nyawa (cek dengan **Preview with debugger** bila perlu).

---

## Bagian B (Unit 5.2): Akun, Identitas Game, & Publikasi ke gd.games

*Label menu mengikuti wiki GDevelop (publishing/web, project-manager/properties, icons); dicek 4 Desember 2026.*

### 1. Siapkan Akun GDevelop (Cukup Sekali)
- Menerbitkan ke gd.games **wajib login** ke akun GDevelop. Buat akun gratis sebelum hari praktik melalui ikon akun di pojok kanan atas GDevelop.
- Akun gratis sudah cukup untuk publikasi dan Proyek Akhir.

### 2. Empat Pengaturan Identitas Game (`Project Manager → Game settings → Properties`)
1. **Game name** dan **Author name**: misalnya `EcoSort: Game Pilah Sampah` dan nama guru/sekolah.
2. **Device orientation**: **Landscape** (sesuai 1280 × 720).
3. **Game resolution resize mode**: biarkan pada pilihan yang tidak mengubah ukuran game (tertulis seperti *No changes to the game size*); pinggiran hitam di ponsel itu normal. *(Nama pilihan persis belum dikonfirmasi di wiki.)*
4. **Ikon**: `Project Manager → Icons and thumbnail → Generate Icons from a file` → pilih gambar persegi **PNG** (misalnya 512 × 512 px) → **Apply**.

### 3. Publikasi Wajib: gd.games
1. Klik **Share** → pilih **gd.games** → klik **Publish game**.
2. Tunggu unggah selesai, salin tautan `https://gd.games/...`, lalu uji di laptop dan ponsel.
- **Memperbarui:** `Share → gd.games → Publish new version` dengan sakelar **Update game page** menyala agar tautan tetap sama.
- **Visibility** (lewat **Edit details**): game dapat disembunyikan dari pencarian/profil tetapi tetap terbuka bagi pemegang tautan; cocok untuk kelas.
- **Tip:** kartu **Analytics** di halaman kelola game (*Game dashboard*) menampilkan jumlah sesi secara gratis; data lebih rinci memerlukan langganan dan tidak dibutuhkan di kursus ini.

### 4. Opsional: Ekspor ke Folder & Android
- **Web (for web gaming platforms)** di menu **Share** mengekspor game ke folder berisi `index.html` + aset; kompres menjadi `.zip` untuk Itch.io. Unggah ke LMS sekolah biasanya perlu bantuan admin.
- **Share → Mobile** membuat berkas Android; hanya diperkenalkan.
- *(Catatan Kurikulum Non-IT: ekspor folder, Android, dan Desktop tidak diwajibkan dan tidak dinilai.)*

---

## Bagian C (Unit 5.3): Praktikum Finalisasi, Publikasi, & Adaptasi *EcoSort 2D*

1. **Langkah 1 — Uji Main 3 Menit:** pastikan `MenuScene` adalah *start scene*; mainkan Menu → Gameplay → GameOver → **Main Lagi**. Bila perlu ubah gaya jatuh `Y 60` (Grup 2) atau jeda timer `"SpawnSampah"` `3` detik. Catat 2–3 perbaikan untuk lembar evaluasi.
2. **Langkah 2 — Identitas Game:** isi **Game name**, **Author name**, **Device orientation: Landscape**, dan ikon (boleh memakai `trash_apple.png` dari paket aset).
3. **Langkah 3 — Terbitkan & Uji di Ponsel:** pastikan sudah login; `Share → gd.games → Publish game`; buka tautan di laptop dan ponsel (seret dengan jari, musik setelah tombol **Mulai**, tulisan terbaca). Perbaikan diterbitkan dengan **Publish new version** + **Update game page**.
4. **Langkah 4 — Adaptasi (Jalur A):** simpan salinan dengan **File → Save as** (misal `PilahHewan`), lalu ganti:

| Yang Diganti | Letaknya | Contoh (Herbivora vs. Karnivora) |
| :--- | :--- | :--- |
| Judul | `TextJudul` di `MenuScene` + **Game name** | "Pilah Hewan: Pemakan Apa?" |
| Latar | Gambar `LatarTaman` | Padang rumput |
| Dua zona target | Gambar animasi `TongOrganik` & `TongAnorganik` (`Idle`, `Terbuka`) | Kandang Herbivora & Karnivora |
| Benda yang dipilah | Animasi baru pada `ItemSampah` | `Sapi`, `Harimau` |
| Kemunculan acak | Dua *sub-event* Grup `Waktu & Kemunculan` (nama animasi + `Jenis`) | `"Sapi"` + `Jenis = "Herbivora"` |
| Penilaian | `LogikaPemilahanEcoSort`: nilai `Jenis` di SUB 1/SUB 2 + tulisan koreksi | "Harimau makan daging. Coba kandang Karnivora!" |
| Petunjuk & kuis refleksi | `TextPetunjuk` + objek kuis `GameOverScene` | "Kambing termasuk hewan apa?" |

Nama objek tidak perlu diganti (siswa tidak melihatnya), sehingga semua aturan lama tetap bekerja. Ulangi Langkah 1–3 untuk proyek hasil adaptasi.

---

## Bagian D: Panduan & Rubrik Proyek Akhir (Capstone Tunggal)

### Dua Pilihan Jalur Produk (Pilih Salah Satu)
1. **Jalur Adaptasi *EcoSort* (Rekomendasi Utama Peserta Non-IT):** memodifikasi proyek *EcoSort 2D* dari Modul 2–4 dengan mengganti tema, gambar, kategori, umpan balik, dan kuis refleksi sesuai mata pelajaran (contoh: kalimat aktif/pasif, bilangan prima/komposit, benda padat/cair, herbivora/karnivora). **Wajib** menambahkan minimal satu keputusan desain baru (bukan sekadar ganti gambar/soal) yang dijelaskan alasannya di GDD final.
2. **Jalur Karya Mandiri (Opsional):** menerbitkan game edukatif baru sesuai GDD Tugas 1 dengan mekanik pilihan sendiri dan alur 3 layar lengkap.

### Berkas yang Dikumpulkan (3 Item)
1. **1 Tautan Game Aktif di gd.games** (dapat dibuka dan dimainkan tanpa login).
2. **1 Lembar Evaluasi & Refleksi Kelas (1 halaman PDF/DOCX).**
3. **1 GDD Final Ringkas (1–2 halaman PDF/DOCX):** revisi draf Tugas 1 dengan templat yang sama, sesuai game yang terbit, ditambah kotak "Catatan Revisi" (apa yang diubah dan mengapa, berdasarkan analisis LM–GM Unit 4.4 bagian 08 atau hasil uji main).

### Cara Menyusun Lembar Evaluasi Kelas (1 Halaman)
Skor tinggi di dalam game belum tentu berarti siswa paham. Lembar ini membandingkan jawaban siswa sebelum dan sesudah bermain:

| Bagian | Isi | Contoh (*EcoSort*) |
| :--- | :--- | :--- |
| 1. Identitas & Tujuan | Mapel, jenjang, 1 tujuan belajar, cara pakai di kelas | IPA kelas 4; membedakan sampah organik/anorganik; 10 menit latihan penguatan |
| 2. 3–5 Soal *Pre/Post-Test* | Soal sama/setara sebelum & sesudah bermain, memakai contoh baru | Kelompokkan: kulit jeruk, sedotan plastik, daun kering, kaca, sisa nasi |
| 3. 2 Pertanyaan Refleksi Siswa | Apa yang dipelajari & apa yang perlu diperbaiki | "Konsep apa yang paling kamu ingat?" "Bagian mana yang paling seru atau perlu diperbaiki?" |
| 4. Catatan *Playtesting* | 2–3 perubahan setelah uji main | Gaya jatuh 60 → 45; huruf petunjuk diperbesar |

*Tip di kelas:* sisihkan 3 menit setelah bermain untuk membahas kesalahan yang paling sering muncul, lalu berikan *post-test*.

### Rubrik Penilaian Proyek Akhir (Skala 100)
| Kriteria | Bobot | Indikator Sangat Baik (86–100) |
| :--- | :---: | :--- |
| 1. Keselarasan Pedagogi, Ketepatan Materi, & GDD Final | **25%** | Tujuan belajar selaras dengan aksi bermain; materi akurat; tersedia umpan balik *graceful failure* yang mendidik; GDD final sesuai game yang terbit dan menjelaskan minimal satu keputusan desain yang direvisi beserta alasannya. |
| 2. Kualitas Visual, UI, & Kemudahan Main | **25%** | Tampilan rapi, teks kontras mudah dibaca di laptop/HP, alur 3 layar (`Menu` → `Gameplay` → `GameOver`) jelas tanpa bingung. |
| 3. Fungsionalitas Mekanika, Skor, Nyawa, & Kuis | **30%** | Tautan gd.games langsung bisa dimainkan tanpa bug macet; interaksi (*Draggable*/tombol), skor, nyawa/waktu, audio, dan tombol *Main Lagi* berjalan lancar. |
| 4. Lembar Evaluasi Kelas & Catatan *Playtest* | **20%** | Tersedia 3–5 soal *pre/post-test* relevan, pertanyaan refleksi siswa, serta bukti catatan perbaikan dari uji main. |

---

## Referensi Utama Modul 5
1. GDevelop Documentation — *Publishing to Web & gd.games*: https://wiki.gdevelop.io/gdevelop5/publishing/web/
2. GDevelop Documentation — *Game icons and thumbnail*: https://wiki.gdevelop.io/gdevelop5/interface/project-manager/icons/
3. GDevelop Documentation — *Game Analytics* (opsional; data rinci memerlukan langganan): https://wiki.gdevelop.io/gdevelop5/interface/games-dashboard/game-analytics/
4. Fullerton, T. (2018). *Game Design Workshop: A Playcentric Approach to Creating Innovative Games* (4th ed.). CRC Press.
5. Plass, J. L., Homer, B. D., & Kinzer, C. K. (2015). *Foundations of game-based learning*. Educational Psychologist, 50(4), 258–283.
