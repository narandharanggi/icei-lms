# Rekomendasi Video Pembelajaran per Subbab (Modul 1–5)

Microcredential *Pengembangan Game Edukatif Berbasis GDevelop*, studi kasus *EcoSort*.
Disusun 4 Desember 2026. **Status: usulan asisten, belum dikonfirmasi pengguna.**

---

## A. Cara Membaca Dokumen Ini

Setiap subbab diberi dua jenis video:

1. **Video inti (rekam sendiri).** Video pendek berbahasa Indonesia yang memakai proyek *EcoSort*. Tidak ada video di YouTube yang mengikuti proyek, nama objek, dan paket aset kursus ini. Karena itu, praktikum dan topik yang tidak punya padanan di luar perlu direkam sendiri.
2. **Video pendamping (YouTube).** Penjelasan dari sumber lain, dipasang sebagai tautan "Tonton juga". Selama video inti belum ada, video ini bisa dipakai sementara.

### Prioritas produksi

| Prioritas | Subbab | Alasan |
|---|---|---|
| **1 — rekam lebih dulu** | 1.2, 1.3, 1.5, 2.4, 3.4, 4.4, 5.2, 5.3 | Tidak ada video luar yang cocok (DPE, LM–GM, publikasi gd.games, semua praktikum *EcoSort*). Peserta non-IT paling butuh contoh langsung di bagian ini. |
| **2 — boleh menyusul** | 1.1, 1.4, 2.1–2.3, 3.1–3.3, 4.1–4.3, 5.1, Proyek Akhir | Sudah ada video pendamping yang layak dipakai sementara. |

Perkiraan beban: **28 video inti, sekitar 2,9–3,6 jam**. Prioritas 1 saja: **15 video, sekitar 1,8–2,2 jam**.

### Pedoman produksi (usulan)

- Video konsep paling lama 6 menit. Video praktikum dipecah per langkah, paling lama 10 menit per video.
- Struktur **15%–75%–10%** dari `TEMP_MEMORY.md`: konteks dan pratinjau hasil, lalu praktik di *EcoSort*, lalu satu contoh adaptasi ke mata pelajaran lain. Formula ini masih menunggu konfirmasi.
- Rekam satu **video pilot** lebih dulu (usulan lama: Unit 2.1) untuk dicek tempo bicara, keterbacaan antarmuka GDevelop pada 1080p, dan kualitas audio.
- Blueprint video V2.1–V3.5 di `TEMP_MEMORY.md` (26 November 2026) dibuat sebelum Modul 2–5 direvisi. Beberapa rinciannya sudah tidak berlaku, misalnya BBText untuk petunjuk, `sfx_jatuh.wav`, dan kontrol keyboard di praktikum Modul 3. Garis besar di dokumen ini mengikuti berkas HTML terbaru.
- Sebelum merekam Unit 1.5, perbaiki dulu penyebutan **tong kuning** di Modul 1 (tong anorganik kini **biru**) agar video tidak mengulang ketidaksesuaian itu.

### Sebelum memasang video pendamping

- Semua tautan berasal dari hasil pencarian web pada 4 Desember 2026. **Isinya belum ditonton.** Cek dulu durasi, versi GDevelop yang dipakai (antarmuka sering berubah), kecocokan istilah dengan materi, dan ketersediaan *subtitle*.
- Label **Resmi?** berarti judul atau playlist-nya mengikuti pola kanal resmi GDevelop (misalnya playlist *Official Intermediate Tutorials*). Pastikan nama kanalnya sebelum ditautkan.
- Untuk video berbahasa Inggris, sarankan peserta menyalakan *subtitle* lalu memilih terjemahan otomatis Bahasa Indonesia.
- Di Open edX, pasang lewat komponen **Video** (tempel URL YouTube) atau sebagai tautan biasa di komponen HTML. Tetap tanpa `<script>`.

Kode bahasa: **[ID]** Indonesia, **[EN]** Inggris, **[TH]** Thailand.

---

## B. Pengantar Kursus

**Video inti (pengampu, 3–5 menit):** sambutan dan gambaran kursus, dibuka dengan trailer *EcoSort* dari naskah `prompter_video_trailer.txt` yang sudah ada. Tempatnya di unit `Video` pada Section 1 Pendahuluan.

---

## C. Modul 1 — Konsep dan Perancangan Game Edukatif

### 1.1 Pengertian dan Ruang Lingkup Game Edukatif
`materi_bagian1_sub1.html` · Prioritas 2

**Video inti (konsep, pengampu, 4–5 menit): "Game edukatif, *game-based learning*, dan gamifikasi: apa bedanya?"**
Definisi dan *playful learning*, empat fondasi hubungan game dengan belajar, tabel perbedaan tiga istilah, 2–3 contoh lintas bidang, ditutup cuplikan *EcoSort*.

Pendamping:
- [Gamification vs Game based Learning](https://www.youtube.com/watch?v=reWxOKrsA00) [EN]: membahas langsung beda GBL dan gamifikasi.
- [Gamifikasi dalam Pembelajaran](https://www.youtube.com/watch?v=LOwFzckHBk4) [ID]
- [Gamification, Membuat Proses Belajar yang Menyenangkan](https://www.youtube.com/watch?v=6CDoJKH2-rk) [ID]

Catatan: dua video berbahasa Indonesia berfokus pada gamifikasi. Pastikan keduanya tidak menyamakan gamifikasi dengan game edukatif.

### 1.2 Merancang Game Edukatif dengan MDA dan DPE
`materi_bagian1_sub2.html` · **Prioritas 1** · unit LMS `1.2.1 Video Pembelajaran` sudah tersedia (Draft)

**Video inti (konsep, 5–6 menit): "Dari MDA ke DPE dengan contoh EcoSort"**
MDA singkat (mekanik, dinamika, estetika), alasan diperluas menjadi DPE, empat lapisan inti (*Learning*, *Storytelling*, *Gameplay*, *User Experience*) di atas *Technology*, dan kapan memakai MDA atau DPE. Tidak ditemukan video yang membahas DPE, jadi video inti ini menutup celahnya.

Pendamping (MDA saja):
- [Explaining the MDA Design Framework](https://www.youtube.com/watch?v=NxiGduvDJ8s) [EN]
- [Game Design & Analysis - MDA and Player Motivation](https://www.youtube.com/watch?v=S_vSeaFYEmI) [EN]
- [Types of Fun in Games](https://www.youtube.com/watch?v=1ULk0-QDsv0) [EN]: pengayaan tentang ragam "keseruan" (estetika).

### 1.3 Metodologi Perancangan Alur Game Edukatif
`materi_modul1_sub3.html` · **Prioritas 1**

**Video inti (konsep, 5–6 menit): "Merancang alur EcoSort: dari tujuan belajar ke *core loop*"**
Analisis pemain dan tujuan belajar; *core loop* *EcoSort* (sampah jatuh → diseret ke tong → umpan balik → skor/nyawa); tabel pemetaan LM–GM; progresi kesulitan dan skema kontrol. Video LM–GM tidak ditemukan, jadi bagian ini wajib direkam.

Pendamping (*core loop* saja):
- [What's your game's core loop?](https://www.youtube.com/watch?v=TzSp47iEFh8) [EN]
- [Game Design 101 - Episode 2 - Loops and Mechanics](https://www.youtube.com/watch?v=ZTmEiW5TJiw) [EN]: membedakan *core loop* dari mekanik.
- [Gameplay Core Loop Basics](https://www.youtube.com/watch?v=2QsEXlZm5mQ) [EN]: empat unsur, yaitu aksi, hadiah, risiko, dan progresi.

### 1.4 Dokumentasi Desain Game Edukatif (GDD)
`materi_modul1_sub4.html` · Prioritas 2

**Video inti (layar + suara, 5–6 menit): "Mengisi templat GDD Tugas 1"**
Tur `Templat_Tugas1_GDD_Modul1.docx`: *One-Sheet*, ringkasan *Ten-Page*, empat komponen edukatif tambahan, dan GDD sebagai dokumen hidup.

Pendamping:
- [GDD One Page template](https://www.youtube.com/watch?v=q96lz725gIw) [EN]: paling dekat dengan format *One-Sheet*.
- [How to Write a Single Game Design Document](https://www.youtube.com/watch?v=9pJUWW1raWI) [EN]
- [Writing Game Design Docs You'll ACTUALLY Use](https://www.youtube.com/watch?v=e43A3ooI6cI) [EN]: sejalan dengan gagasan dokumen hidup yang ringkas.

### 1.5 Studi Kasus EcoSort: Petualangan Pilah Sampah
`materi_modul1_sub5_ecosort.html` · **Prioritas 1**

**Video inti (konsep, 4–5 menit): "Membedah rancangan EcoSort"**
Membaca *One-Sheet*, dekonstruksi MDA dan empat lapisan DPE, lalu storyboard empat layar. Bisa dibuka dengan trailer *EcoSort*. Tidak ada video pendamping karena isinya khas kursus ini.

---

## D. Modul 2 — Mengenal GDevelop dan Merakit Panggung

### 2.1 Mengenal GDevelop, Membuat Proyek, dan Menata Ruang Kerja
`materi_modul2_sub1.html` · Prioritas 2 · kandidat video pilot

**Video inti (layar, 6–8 menit):** membuka GDevelop, membuat proyek `EcoSort2D`, mengatur dasar proyek, mengenal panel ruang kerja, dan empat kendala pemula beserta solusinya.

Pendamping:
- [Beginner's Guide To GDevelop](https://www.youtube.com/watch?v=595-swNh0Mw) [EN, Resmi?]
- [[Part 0]: Belajar Buat Game Cara Install Gdevelop](https://www.youtube.com/watch?v=j2o8AJqTKOk) [ID]: pemasangan GDevelop.
- [Working with Layers](https://www.youtube.com/watch?v=hMUnVD_t-jc) [EN]: pengayaan tentang lapisan (*layers*).

### 2.2 Objek Gambar untuk Arena EcoSort
`materi_modul2_sub2.html` · Prioritas 2

**Video inti (layar, 6–8 menit):** Sprite `TongOrganik` dengan animasi `Idle`/`Terbuka`, `ItemSampah` beranimasi, Tiled Sprite `LantaiTanah` (dibandingkan dengan Sprite biasa yang melar), dan Particle Emitter `EfekBenar`.

Pendamping:
- [Sprite Object - In Depth Tutorial - GDevelop](https://www.youtube.com/watch?v=2eOhvUIL4vg) [EN, Resmi?]
- [Particle Emitter - In Depth Tutorial](https://www.youtube.com/watch?v=mqXYlsOENpg) [EN, Resmi?]
- Tiled Sprite: video khusus tidak ditemukan.

### 2.3 Papan Skor, Petunjuk, dan Tombol EcoSort
`materi_modul2_sub3.html` · Prioritas 2

**Video inti (layar, 5–7 menit):** tiga aturan antarmuka ramah siswa; objek Text `TextScore`, `TextLife`, `TextWaktu`, `TextPetunjuk`; Panel Sprite `PanelHUD` yang sudutnya tidak gepeng; tombol `BtnMulai` dari Panel Sprite dan Text.

Pendamping:
- [USING PANEL SPRITE IN GDEVELOP](https://www.youtube.com/watch?v=QaP3LYnvRag) [EN]
- [Reusable and resizable buttons using 9-Patch objects](https://www.youtube.com/watch?v=UpNXPRNwh5s) [EN]: *9-patch* adalah nama lain Panel Sprite.
- [Introduction to buttons in GDevelop 5](https://www.youtube.com/watch?v=eVtj3BUiWZc) [EN]: tombol berubah warna saat disorot dan memindah scene. Pindah scene baru dibahas di Modul 3.

Catatan: sebagian video tombol memakai objek tombol bawaan atau ekstensi, sedangkan modul ini merakit tombol dari dua objek yang sudah dikenal. Sampaikan bahwa keduanya sah.

### 2.4 Praktikum: Merakit Panggung EcoSort 2D
`materi_modul2_sub4_ecosort.html` · **Prioritas 1**

**Video inti (layar, 3 video @ 8–10 menit), mengikuti Tujuh Tahap Praktik:**
- **2.4a — Tahap 1–3:** unduh dan tata paket aset (tunjukkan tombol "Unduh Paket Aset (.zip)"), buat proyek dan tiga scene, susun tiga lapisan, pasang `LatarTaman` dan `LantaiTanah`.
- **2.4b — Tahap 4–5:** tong, sampah, efek kilau, lalu papan skor di `UILayer`.
- **2.4c — Tahap 6–7:** judul dan tombol di `MenuScene`, cocokkan dengan Tabel Master Objek, lalu Preview dan simpan.

Pendamping:
- [Step by Step - Bikin Game "Platformer" Dengan GDevelop [Part 1/3]](https://www.youtube.com/watch?v=5tucmKjOGi8) [ID]: contoh lain merakit scene dalam bahasa Indonesia (genre berbeda).

---

## E. Modul 3 — Event: Menghidupkan Permainan

### 3.1 Dasar Event System dan Pemicu Interaksi Utama
`materi_modul3_sub1.html` · Prioritas 2

**Video inti (layar, 5–6 menit):** logika JIKA → MAKA, cara mesin membaca aturan dari atas ke bawah 60 kali per detik, *Trigger once*, lalu tiga pemicu: input keyboard dan mouse/sentuh, tabrakan (*collision*), dan pindah layar (*Change the scene*). Contoh di *EcoSort* dan satu mata pelajaran lain.

Pendamping:
- [No-Code Game logic In GDevelop - Beginner Tutorial](https://www.youtube.com/watch?v=ZDo44sQsqZs) [EN, Resmi?]
- [Creating a scene change button in GDevelop](https://www.youtube.com/watch?v=unEEdMvGF5E) [EN]: tombol pindah scene.
- [[BAGIAN 1] Tutorial Bikin Game "Geometry Monster" dengan GDevelop](https://www.youtube.com/watch?v=_o-rYvQDYgg) [ID]: contoh menyusun event tanpa kode.

### 3.2 Alur Logika Bertingkat dan Perulangan
`materi_modul3_sub2.html` · Prioritas 2

**Video inti (layar, 5–6 menit):** event tanpa kondisi, *sub-event*, pola JIKA–SELAIN ITU dengan *Invert*, *For each* dan *Repeat*, lalu pohon keputusan *EcoSort*.

Pendamping:
- [Object Picking - Intermediate Tutorial - GDevelop](https://www.youtube.com/watch?v=KzC2dHa_SJE) [EN, Resmi?]: cara GDevelop "memilih" objek yang memenuhi kondisi, dasar untuk memahami *For each*.
- Video khusus *sub-event* dan *Invert* tidak ditemukan; video inti menutup celah ini.

### 3.3 Gerak Objek, Kamera Dasar, dan Kerapian Event Sheet
`materi_modul3_sub3.html` · Prioritas 2

**Video inti (layar, 5–6 menit):** *Instant force* dibandingkan *Permanent force* (demo sampah yang melesat seperti roket), rotasi, kamera di `BaseLayer`, *Groups* dan *Comments*, *External Events* dan *Link*.

Pendamping:
- [How to move an object (forces)](https://www.youtube.com/watch?v=3pAl7CeYniM) [EN]
- [Lesson 6 Modular Code with External Events](https://www.youtube.com/watch?v=uiMiiurFMK4) [EN]
- Alternatif: [GDevelop 5 External Events](https://www.youtube.com/watch?v=ESa2wZHFaGk) [EN]

### 3.4 Praktikum: Menghidupkan Permainan EcoSort
`materi_modul3_sub4_ecosort.html` · **Prioritas 1**

**Video inti (layar, 3 video @ 8–10 menit):**
- **3.4a — Langkah 1–2:** persiapan singkat, grup persiapan layar (musik setelah izin browser) dan grup gerak (jatuh `Y 60`, aturan seret manual).
- **3.4b — Langkah 3:** grup logika pemilahan dengan nama animasi dan *Invert*, pesan koreksi, tong `Terbuka` → `Wait 1 seconds` → `Idle`.
- **3.4c — Langkah 4 dan ceklis:** merapikan event, lalu ceklis Preview.

Pendamping:
- [Changing Animations - Intermediate Tutorial](https://www.youtube.com/watch?v=KOO9p4XKT8c) [EN, Resmi?]: memeriksa dan mengganti animasi lewat event.

---

## F. Modul 4 — Variabel, Behavior, dan Kuis

### 4.1 Variabel dan HUD Dinamis
`materi_modul4_sub1.html` · Prioritas 2

**Video inti (layar, 5–6 menit):** tiga tipe data, tiga lingkup (global, scene, objek), membuat dan mengubah nilai variabel, menampilkan `Score` di `TextScore`, batasan variabel global saat browser di-*refresh*, dan memantau nilai lewat Debugger.

Pendamping:
- [Variabel global, scene, dan objek (seri *Platform Game*, bagian 8)](https://www.youtube.com/watch?v=waiHOsIjqbE) [EN]
- [Global Variables and Text](https://www.youtube.com/watch?v=digug6n8pPA) [EN]: menampilkan variabel di objek Text.
- [Gdevelop Debugger and Profiler Tutorial](https://www.youtube.com/watch?v=1bnqnTD9XRc) [EN]: sekitar 6 tahun lalu; tampilan Debugger kemungkinan sudah berubah.

### 4.2 Behaviors, Object Group, Audio Web, dan Scene Timer
`materi_modul4_sub2.html` · Prioritas 2

**Video inti (layar, 6–8 menit):** memasang *Draggable*, *Tween*, dan *Anchor*; *Object Group*; musik latar dan aturan *autoplay* browser; timer hitung mundur dan kemunculan sampah acak.

Pendamping:
- [Extensions And Behaviors In GDevelop - Beginner Tutorial](https://www.youtube.com/watch?v=6LYmbp6XL_M) [EN, Resmi?]
- [ADDING DRAG IN GDEVELOP](https://www.youtube.com/watch?v=lci4vJzoDM8) [EN]: membuat objek bisa diseret.
- [Timers And Delays - Intermediate Tutorial](https://www.youtube.com/watch?v=mHiEnvE9iqE) [EN, Resmi?]
- [Music & Sounds - GDevelop 5 Tutorial 08](https://www.youtube.com/watch?v=C0kbeNPy6CY) [EN]
- Pengayaan: [Squash, Stretch, and More - In Depth Tween Tutorial](https://www.youtube.com/watch?v=vdYi8Miwv2E) [EN, Resmi?]
- *Anchor*: video khusus tidak ditemukan.

### 4.3 Kuis Edukatif, Nyawa, Game Over, dan Alur 3 Scene
`materi_modul4_sub3.html` · Prioritas 2

**Video inti (layar, 6–8 menit):** kuis pilihan ganda berurutan bertema *EcoSort* dengan umpan balik, sekilas kuis isian (opsional), Game Over dengan dua event, rekor di awal `GameOverScene`, dan tombol "Main Lagi".

Pendamping:
- [How to Make a Simple Quiz Game in GDevelop](https://www.youtube.com/watch?v=eov275aova8) [EN]
- [Ep.31 Making a Game Over Screen (Making your First Game in GDevelop)](https://www.youtube.com/watch?v=sMZof9PmogI) [EN]
- [End Screen and Restart Lesson 7](https://www.youtube.com/watch?v=__kpRXtftWQ) [EN]

Catatan: susunan kuis di video bisa berbeda dari materi. Pakai sebagai pembanding, bukan pengganti.

### 4.4 Praktikum: Skor, Nyawa, Draggable, Audio, dan Kuis
`materi_modul4_sub4_ecosort.html` · **Prioritas 1**

**Video inti (layar, 3 video @ 8–10 menit):**
- **4.4a — Langkah 1–2:** membuat variabel, mengganti aturan seret dengan *Draggable*.
- **4.4b — Langkah 3–4:** waktu, sampah muncul otomatis, papan skor, lalu skor dan nyawa di logika pemilahan.
- **4.4c — Langkah 5–6 dan ceklis:** Game Over saat nyawa atau waktu habis, `MenuScene` dan `GameOverScene`, lalu ceklis Preview.

Tidak ada video pendamping.

---

## G. Modul 5 — Uji Main, Publikasi, dan Proyek Akhir

### 5.1 Playtesting dan Balancing Ringan
`materi_modul5_sub1.html` · Prioritas 2

**Video inti (layar + kamera, 4–5 menit):** siklus desain tiga langkah, empat aspek pengamatan, dan demo singkat: rekan mencoba *EcoSort*, lalu gaya jatuh diubah dari `Y 60` ke `Y 45`.

Pendamping:
- [Playtesting (Extra Credits)](https://www.youtube.com/watch?v=on7endO4lPY) [EN]
- [Playtesting: Avoiding Evil Data (GDC)](https://www.youtube.com/watch?v=6EUeYu0aPn4) [EN]: ceramah konferensi, untuk pengayaan.

### 5.2 Konfigurasi Pra-Publikasi dan Publikasi Web
`materi_modul5_sub2.html` · **Prioritas 1**

**Video inti (layar, 6–7 menit):** membuat akun GDevelop, empat pengaturan identitas, `Share → gd.games → Publish game`, memperbarui lewat `Publish new version` dengan `Update game page` menyala, mengatur `Visibility`, dan sekilas ekspor ke folder.

Pendamping (terbatas, tidak ditemukan video gd.games berbahasa Indonesia atau Inggris yang jelas):
- [Publish your game on Itch.io](https://www.youtube.com/watch?v=HE8JauEOyhw) [EN]: untuk bagian opsional ekspor ke folder.
- [การ share เกมที่สร้างด้วย Gdevelop บน Clound GD.Game](https://www.youtube.com/watch?v=AkYx3UEr5Ec) [TH]: hanya sebagai rujukan visual bagi perekam video, tidak untuk peserta.

### 5.3 Praktikum: Finalisasi, Publikasi, dan Adaptasi EcoSort
`materi_modul5_sub3_ecosort.html` · **Prioritas 1**

**Video inti (layar, 2 video @ 8–10 menit):**
- **5.3a — Langkah 1–3:** uji main tiga menit, melengkapi identitas game, terbit ke gd.games, lalu membuka tautan di ponsel (sertakan rekaman layar ponsel saat menyeret sampah).
- **5.3b — Langkah 4:** `File → Save as`, lalu contoh adaptasi Herbivora/Karnivora mengikuti tabel "apa diganti di mana".

Tidak ada video pendamping.

### Proyek Akhir
`proyek_akhir_modul5.html` · Prioritas 2

**Video inti (pengampu, 3–4 menit):** pilihan jalur produk, dua item pengumpulan, cara menyusun lembar evaluasi satu halaman (*pre/post-test*, refleksi siswa, catatan uji main), dan rubrik skala 100.

---

## H. Rekap Jumlah dan Durasi Video Inti

| Modul | Jumlah video | Perkiraan durasi | Prioritas 1 |
|---|---|---|---|
| Modul 1 | 5 | 23–28 menit | 1.2, 1.3, 1.5 |
| Modul 2 | 6 | 41–53 menit | 2.4a–c |
| Modul 3 | 6 | 39–48 menit | 3.4a–c |
| Modul 4 | 6 | 41–52 menit | 4.4a–c |
| Modul 5 + Proyek Akhir | 5 | 29–36 menit | 5.2, 5.3a–b |
| **Total** | **28** | **±2,9–3,6 jam** | **15 video** |

Video pengantar kursus (bagian B) di luar hitungan ini.
