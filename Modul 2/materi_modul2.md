# Materi Modul 2: Arsitektur Lingkungan Kerja dan Tata Kelola Objek di GDevelop

Terakhir diperbarui: 3 Desember 2026 (Asia/Jakarta).  
Bagian dari: **Silabus Microcredential — Pengembangan Game Edukatif Berbasis GDevelop (5 Modul)**.  
Sasaran audiens materi: guru, dosen, pengembang instruksional, dan mahasiswa tingkat pemula **tanpa latar belakang IT** yang mulai menerjemahkan cetak biru *EcoSort* (Modul 1) ke dalam **GDevelop 5**.

> **Revisi 3 Desember 2026 (atas arahan pengguna):** materi Modul 2 dipusatkan pada **dasar yang benar-benar dipakai untuk merakit *EcoSort***. Topik yang tidak dipakai proyek (instalasi Linux/seluler, *package name*, mode resolusi lain, *pixel art*, *Instance List* sebagai audit, *custom points*, poligon cembung, *blend mode*, *Tilemap*, *2D Light*, *BBText*, *Bitmap Text*, *Slider*, *Resource Bar*, *Panel Sprite Button*) dihapus dari materi wajib dan hanya disebut sebagai pengayaan. Versi lengkap sebelumnya disimpan di `_arsip_pra_revisi_2026-12-03/materi_modul2.md`.

---

## Ringkasan Modul 2

* **Tujuan Modul**: Peserta mampu menyiapkan GDevelop 5, membuat dan mengatur proyek *EcoSort2D*, menata ruang kerja dan tiga lapisan visual, membuat objek arena, serta merakit papan skor dan tombol, sehingga panggung *EcoSort* siap diberi aturan main pada Modul 3.
* **Prinsip Cakupan**: setiap topik harus menjawab pertanyaan *"apakah ini dipakai untuk membuat EcoSort di Modul 2–5?"*. Jika tidak, topik dipindah ke pengayaan.
* **Pokok Bahasan (4 unit)**:
  1. **Unit 2.1 — Mengenal GDevelop, Membuat Proyek, & Menata Ruang Kerja**: aplikasi desktop vs. web, akun gratis (wajib, untuk publikasi Modul 5), folder `assets/`, proyek 1280 × 720 dengan *No changes to the game size*, tiga *scene*, panel kerja, *Object* vs. *Instance*, penamaan objek, membaca X/Y, tiga lapisan, *Preview*.
  2. **Unit 2.2 — Objek Gambar untuk Arena EcoSort**: *Sprite* (animasi bernama, *Loop*, area sentuh/*collision mask*, titik *Center*), *Tiled Sprite* (lantai), *Particle Emitter* (efek kilau dengan 4 pengaturan).
  3. **Unit 2.3 — Papan Skor, Petunjuk, & Tombol EcoSort**: tiga aturan UI ramah siswa, objek *Text* (skor, nyawa, waktu, petunjuk), *Panel Sprite* (papan skor), tombol = *Panel Sprite* + *Text*.
  4. **Unit 2.4 — Praktikum Panggung *EcoSort 2D***: tujuh tahap, tabel master 11 objek `GameplayScene`, judul dan tombol di `MenuScene`, 6 kendala umum, ceklis *self-check*.
* **Lima jenis objek yang diajarkan**: *Sprite*, *Tiled Sprite*, *Particle Emitter*, *Text*, *Panel Sprite*.
* **Keterkaitan Asesmen** (skema resmi 27 November 2026): asesmen berbobot Modul 2 hanya **Kuis Pilihan Ganda** (`kuis_modul2.txt`, 25 soal, 10%). Praktikum bersifat *self-check*; proyek yang sama dilanjutkan di Modul 3–4 dan dinilai pada **Proyek Akhir Modul 5**.

### Paket Berkas LMS Modul 2

| Berkas | Isi |
| :--- | :--- |
| `pengantar_modul2.html` | Pengantar, sasaran, fokus, proyek berjalan |
| `capaian_modul2.html` | 6 capaian pembelajaran |
| `peta_jalan_modul2.html` | Alur 4 unit |
| `materi_modul2_sub1.html` | Unit 2.1 |
| `materi_modul2_sub2.html` | Unit 2.2 |
| `materi_modul2_sub3.html` | Unit 2.3 |
| `materi_modul2_sub4_ecosort.html` | Unit 2.4 (praktikum) |
| `penutup_modul2.html` | Rangkuman 4 pilar & 7 poin kesiapan |
| `kuis_modul2.txt` & `kisi_kisi_asesmen_modul2.md` | Kuis 25 soal & kisi-kisi |

### Kebutuhan dari Modul 3–5 yang Dipenuhi Modul 2

| Dibutuhkan di | Kebutuhan | Disiapkan di Modul 2 |
| :--- | :--- | :--- |
| Modul 3 | `ItemSampah` beranimasi `Apel`/`Daun`/`BotolPlastik`; `TongOrganik`/`TongAnorganik` beranimasi `Idle`/`Terbuka`; area sentuh untuk *Collision* | Unit 2.2 & praktikum Tahap 4 |
| Modul 3 | `EfekBenar` untuk dimunculkan saat benar | Unit 2.2 bagian 3 |
| Modul 3 | `LantaiTanah`, `LatarTaman`, `PanelHUD`, `TextScore`, `TextLife`, `TextPetunjuk` | Praktikum Tahap 3 & 5 |
| Modul 3 | Kamera pada `BaseLayer`, HUD diam di `UILayer` | Unit 2.1 bagian 3.4 |
| Modul 4 | `TextWaktu` untuk hitung mundur | Unit 2.3 & praktikum Tahap 5 |
| Modul 4 | `MenuScene` (judul + `BtnMulai`), `GameOverScene` | Unit 2.1 bagian 2.4, Unit 2.3 bagian 4, praktikum Tahap 6 |
| Modul 5 | Akun GDevelop untuk publikasi `gd.games` | Unit 2.1 bagian 1.2 |

---

## Bagian A: Mengenal GDevelop, Membuat Proyek, dan Menata Ruang Kerja (Unit 2.1)

*Sumber utama: dokumentasi resmi GDevelop 5 ([Getting Started](https://wiki.gdevelop.io/gdevelop5/getting_started/), [Basic Game Making Concepts](https://wiki.gdevelop.io/gdevelop5/tutorials/basic-game-making-concepts/)) dan ringkasan terverifikasi pengguna pada `MEMORY.md` Bagian 7.*

### A.1 Mengenal GDevelop 5 dan Cara Menjalankannya
* GDevelop 5 adalah *game engine* gratis, *open-source*, dan **tanpa kode**: gambar disusun di panggung visual, aturan main dirakit dari blok **JIKA … MAKA …** (Modul 3), dan hasilnya dapat dimainkan lewat tautan web.
* **Dua cara menjalankan**:

| Cara | Untuk | Langkah singkat |
| :--- | :--- | :--- |
| **Aplikasi desktop (disarankan)** | Laptop/PC Windows atau macOS | `gdevelop.io/download` → unduh sesuai OS → pasang (Windows: `.exe` → *Next*; macOS: `.dmg` → seret ke *Applications*). Stabil, bisa tanpa internet. |
| **Aplikasi web** | Lab terkunci, Chromebook | Buka `editor.gdevelop.io` di Chrome/Edge/Firefox; simpan proyek ke *cloud* akun GDevelop. |

* **Saat pertama membuka**:
  1. **Buat akun GDevelop gratis (wajib)** lewat tombol akun di layar beranda. Akun diperlukan pada Modul 5 untuk menerbitkan ke `gd.games`.
  2. **Biarkan bahasa antarmuka Inggris** agar nama menu cocok dengan modul.
  3. Mulai proyek *EcoSort* dari menu **Create**.

### A.2 Membuat Proyek dan Mengatur Dasarnya
* **Folder proyek dibuat lebih dulu**:

```text
EcoSort2D/
|-- EcoSort2D.json       <-- berkas proyek (dibuat otomatis oleh GDevelop)
`-- assets/
    |-- Background/      <-- latar_langit.png, tile_tanah.png, panel_hud.png
    |-- Tempat Sampah/   <-- tong_hijau_*.png, tong_biru_*.png (6 gambar)
    |-- Sampah/          <-- trash_*.png (10 gambar)
    `-- Audio/           <-- Backsound Brainfruits.mp3 (dipakai di Modul 3)
```

  Berkas yang dipindah atau diganti nama di luar GDevelop memutus tautan sehingga gambar hilang dari game.
* **Membuat proyek**: **Create** → **New empty project** → penyimpanan komputer lokal (aplikasi web: *cloud*) → nama `EcoSort2D` → **Create project**.
* **Properti game** (*Project Manager* → *Game settings* → *Properties*), cukup tiga isian:

| Isian | Nilai | Alasan |
| :--- | :--- | :--- |
| *Project name* | `EcoSort2D` | Nama proyek |
| *Game resolution* | 1280 × 720 | Layar mendatar 16:9 untuk proyektor, laptop, ponsel dimiringkan |
| *Game resolution resize mode* | *No changes to the game size* | Gambar tidak melar/gepeng; sisa layar diberi bingkai tipis |

  Ikon, layar pemuatan, dan pengaturan publikasi lain dirapikan pada Modul 5.
* **Tiga *scene* EcoSort**:

| *Scene* | Isi | Dipakai di |
| :--- | :--- | :--- |
| `MenuScene` | Judul + tombol Mulai | Disiapkan Modul 2, diaktifkan Modul 4 |
| `GameplayScene` | Arena pilah sampah | Modul 2–4 |
| `GameOverScene` | Skor akhir, kuis refleksi, Main Lagi | Modul 4 |

  Langkah: ganti nama *scene* bawaan menjadi `GameplayScene` (titik tiga → *Rename*), tambah dua *scene* dengan **Add a scene**, lalu **Set as start scene** pada `GameplayScene` selama Modul 2–3 (dipindah ke `MenuScene` pada Modul 4).

### A.3 Mengenal Panel Ruang Kerja

| Panel | Analogi | Fungsi untuk *EcoSort* |
| :--- | :--- | :--- |
| *Project Manager* | Ruang tata usaha | Properti game dan daftar *scene* |
| Kanvas *Scene Editor* | Panggung kelas | Menata letak objek; kotak tengah = area terlihat siswa |
| *Objects Panel* | Lemari alat peraga | Membuat dan menyimpan objek |
| *Properties Panel* | Kartu identitas | Posisi, ukuran, lapisan objek terpilih |
| *Layers Panel* | Mika bertumpuk | Memisahkan latar, arena, papan skor |
| Tombol **Preview** | Gladi bersih | Mencoba game seketika |

* **Bekerja di kanvas**: seret untuk memindah; tahan **Shift** saat menarik sudut agar tidak gepeng; gulir roda mouse untuk *zoom*, tahan **Spasi** + seret untuk menggeser pandangan.
* ***Object* vs. *Instance***: *Object* = cetakan di *Objects Panel* (menghapusnya menghapus semua salinan); *Instance* = salinan di kanvas (menghapusnya tidak menghapus cetakan).
* **Penamaan objek**: tanpa spasi, tiap kata diawali kapital, menggambarkan isi (`TongOrganik`, `ItemSampah`, `TextScore`, `BtnMulai`). Awalan `Text` untuk teks dan `Btn` untuk tombol. Nama diketik ulang di Modul 3–4 sehingga harus konsisten.
* **Membaca posisi**: titik (0, 0) di **pojok kiri atas**; X makin besar ke kanan, Y makin besar **ke bawah** (Y = 620 dekat dasar layar 720). *Width/Height* = ukuran; *Layer* = lapisan; *Z-Order* = urutan tumpukan dalam satu lapisan (angka lebih besar di depan).
* **Tiga lapisan *EcoSort*** (atas → bawah):

| Lapisan | Isi | Catatan |
| :--- | :--- | :--- |
| `UILayer` | Papan skor, teks, tombol | Diam saat kamera bergerak (Modul 3) |
| `BaseLayer` | Tong, sampah, lantai, efek | **Lapisan bawaan GDevelop yang tampil sebagai *Base layer***; tidak perlu dibuat |
| `BackgroundLayer` | Latar taman | Dikunci (ikon gembok) |

  **Aturan utama: lapisan lebih kuat daripada *Z-Order*.** Cara membuat: *Layers Panel* → **Add a layer** dua kali (`UILayer`, `BackgroundLayer`) → seret `BackgroundLayer` ke bawah *Base layer* (lapisan teratas di daftar tampil paling depan).
* **Kebiasaan *Preview***: uji setiap selesai beberapa langkah. Tip: *Instance List* membantu menemukan salinan yang tertimbun.

### A.4 Empat Kendala Pemula
1. Gambar melar/gepeng → ulangi sambil menahan **Shift**.
2. Gambar hilang/kosong → kembalikan berkas ke `assets/` dengan nama semula.
3. Teks skor tertutup gambar → pindahkan teks ke `UILayer`.
4. Game dibuka dari halaman yang salah → periksa **Set as start scene**.

---

## Bagian B: Objek Gambar untuk Arena EcoSort (Unit 2.2)

*Sumber utama: [Sprite](https://wiki.gdevelop.io/gdevelop5/objects/sprite/), [Tiled Sprite](https://wiki.gdevelop.io/gdevelop5/objects/tiled_sprite/), [Particles Emitter](https://wiki.gdevelop.io/gdevelop5/objects/particles_emitter/).*

### B.1 *Sprite*: Gambar yang Bisa Berganti Tampilan
* Satu *Sprite* boleh berisi beberapa **animasi** (tampilan). `TongOrganik`/`TongAnorganik`: `Idle` (tertutup) & `Terbuka`. `ItemSampah`: `Apel`, `Daun`, `BotolPlastik`. **Satu objek untuk semua jenis sampah**; tampilannya diganti pada Modul 3–4.
* **Langkah**: *Objects Panel* → **+ Add a new object** → **Sprite** → isi **Object name** → **+ Add a sprite** (pilih gambar dari `assets/Tempat Sampah/` atau `assets/Sampah/`) → isi **animation name** → untuk tampilan berikutnya **+ Add an animation** → **Apply** → seret ke kanvas.
* **Nama animasi harus persis** (huruf kapital dan tanpa spasi tambahan) karena dipanggil dengan nama pada Modul 3 (mis. ganti animasi menjadi `"Terbuka"`).
* ***Loop***: dicentang = animasi berulang (maskot bernapas); tidak dicentang = diputar sekali lalu berhenti di gambar terakhir (tutup membuka, selebrasi). Animasi satu gambar tidak terpengaruh. Kecepatan (ikon jam, bawaan 0,08 detik/gambar) dibiarkan bawaan.
* **Area sentuh (*collision mask*)**: yang diperiksa saat "sampah menyentuh tong" adalah kotak area sentuh, bukan gambar yang terlihat; bawaannya sebesar seluruh berkas gambar termasuk bagian transparan. Jika tong punya ruang kosong lebar: **Edit collision masks** → centang **Use a custom collision mask** (klik **+** bila belum ada kotak) → seret titik merah agar pas badan tong → **Apply**. Cukup kotak 4 titik; bentuk berlekuk ke dalam tidak didukung. Sampah kecil biasanya cukup kotak bawaan.
* **Titik *Center***: poros putaran (sampah berputar saat jatuh di Modul 3) sudah otomatis di tengah gambar; dibiarkan bawaan.

### B.2 *Tiled Sprite*: Lantai yang Tidak Melar
* *Sprite* kecil yang ditarik selebar 1280 px menjadi kabur; *Tiled Sprite* **mengulang** gambar seperti ubin sehingga tetap tajam dan ringan.
* **Langkah**: **+ Add a new object** → **Tiled Sprite** → nama `LantaiTanah` → gambar `assets/Background/tile_tanah.png` (64 × 128, tanah oranye bergelombang) → **Apply** → seret dan atur lebar/tinggi.
* Syarat gambar ubin: *seamless* (tepi kiri menyambung tepi kanan, atas menyambung bawah).

### B.3 Efek Kilau `EfekBenar` (*Particle Emitter*)
* Menyemburkan banyak titik kecil sebagai **umpan balik positif** saat sampah masuk tong yang benar (dipicu di Modul 3).
* Cukup ubah empat pengaturan, sisanya bawaan:

| Pengaturan | Nilai | Arti |
| :--- | :--- | :--- |
| Jenis partikel | Bentuk lingkaran (bukan gambar), warna kuning | Tidak perlu berkas gambar |
| *Tank* | `30` | Total partikel; berhenti setelah 30 keluar |
| *Flow* | `-1` | Semua partikel disemburkan sekaligus (dokumentasi resmi) |
| Masa hidup partikel | ± `0.7` detik | Cepat hilang, game tetap ringan |

* Salinan di kanvas meletus sekali saat *Preview*; setelah sesuai, salinan **boleh dihapus** karena objeknya tetap di *Objects Panel* dan dimunculkan lewat aturan pada Modul 3.

---

## Bagian C: Papan Skor, Petunjuk, dan Tombol EcoSort (Unit 2.3)

*Sumber utama: [Text](https://wiki.gdevelop.io/gdevelop5/objects/text/), [Panel Sprite](https://wiki.gdevelop.io/gdevelop5/objects/panel_sprite/).*

### C.1 Tiga Aturan Antarmuka Ramah Siswa
1. **Semua UI di `UILayer`** — tidak tertutup gambar lain dan diam saat kamera bergerak.
2. **Mudah dibaca** — huruf minimal 20 px, kontras (teks gelap di atas panel terang), petunjuk pendek.
3. **Beri jarak dari tepi** — sekitar 24 px dari tepi layar; tombol sentuh minimal 48 × 48 px.

Landasan: antarmuka yang jelas mengurangi beban pikiran yang tidak perlu sehingga perhatian siswa tertuju pada materi (Plass dkk., 2015).

### C.2 Objek *Text*
* Menampilkan tulisan yang **bisa diubah otomatis** oleh aturan (Modul 3–4). Langkah: **+ Add a new object** → **Text** → nama → tulisan awal, ukuran, warna, tebal → **Apply** → seret ke `UILayer`.

| Objek | Tulisan awal | Diubah di |
| :--- | :--- | :--- |
| `TextScore` | `Skor: 0` | Modul 3–4 |
| `TextLife` | `Nyawa: 3` | Modul 4 |
| `TextWaktu` | `Waktu: 60` | Modul 4 |
| `TextPetunjuk` | `Seret sampah ke tong yang tepat!` | Modul 3 (pesan koreksi) |

* Font bawaan sudah cukup; font `.ttf`/`.otf` opsional (simpan di `assets/`, pakai seragam).

### C.3 Objek *Panel Sprite*
* Memotong gambar kecil menjadi 9 bagian: **empat sudut tetap utuh**, tepi dan tengah mengikuti ukuran kotak.
* **Langkah**: **+ Add a new object** → **Panel Sprite** → nama `PanelHUD` → gambar `assets/Background/panel_hud.png` (64 × 64, sudut 16 px) → keempat **margin** (*Top, Bottom, Left, Right*) = **16** → **Apply** → seret ke `UILayer` dan lebarkan.
* Sudut masih melar → margin masih 0/terlalu kecil. *Panel Sprite* untuk kotak/papan diam; gambar berganti tampilan tetap *Sprite*.

### C.4 Tombol = Papan + Label
* `BtnMulai` (*Panel Sprite*, ± 240 × 72 px) sebagai papan yang nanti "diklik" pada aturan Modul 4, ditambah `TextMulai` (*Text* "Mulai") di depannya dengan *Z-Order* lebih besar.
* Pola sama dipakai untuk `BtnMainLagi` dan tombol jawaban di Modul 4.

---

## Bagian D: Praktikum Panggung *EcoSort 2D* (Unit 2.4)

Praktikum menata panggung saja; **belum ada aturan main** (Modul 3) maupun variabel, *Draggable*, timer (Modul 4).

### D.1 Aset

Paket aset modul tersedia di `2. Modul\Modul 2\assets\`. Peserta mengunduh `Aset_EcoSort_Modul2.zip` lewat tombol di Unit 2.4 (berkas ZIP harus diunggah pengampu ke Open edX *Files & Uploads*), mengekstraknya, lalu menaruh folder `assets/` di dalam `EcoSort2D/`. Isinya empat folder: `Background/`, `Tempat Sampah/`, `Sampah/`, dan `Audio/`.

| Path berkas | Objek | Ukuran |
| :--- | :--- | :--- |
| `assets/Background/latar_langit.png` | `LatarTaman` | 1280 × 720 |
| `assets/Background/tile_tanah.png` | `LantaiTanah` | 64 × 128 (*seamless* kiri-kanan) |
| `assets/Tempat Sampah/tong_hijau_tutup.png`, `tong_hijau_buka_1.png`, `tong_hijau_buka_2.png` | `TongOrganik` | 160 × 252, transparan |
| `assets/Tempat Sampah/tong_biru_tutup.png`, `tong_biru_buka_1.png`, `tong_biru_buka_2.png` | `TongAnorganik` | 160 × 252, transparan |
| `assets/Sampah/trash_apple.png`, `trash_leaf.png`, `trash_bottle.png` (wajib) | `ItemSampah` | 70–133 px, transparan |
| 7 gambar lain di `assets/Sampah/` (opsional) | `ItemSampah` | 70–133 px, transparan |
| `assets/Background/panel_hud.png` | `PanelHUD`, `BtnMulai` | 64 × 64, sudut 16 px |
| (tanpa gambar) | `EfekBenar` | partikel lingkaran kuning |
| `assets/Audio/Backsound Brainfruits.mp3` | musik latar (Modul 3) | MP3, ± 3,8 MB |

**Pengelompokan 10 gambar sampah** (nama animasi → berkas):

| Organik | Anorganik |
| :--- | :--- |
| `Apel` → `trash_apple.png` (wajib) | `BotolPlastik` → `trash_bottle.png` (wajib) |
| `Daun` → `trash_leaf.png` (wajib) | `Kardus` → `trash_box.png` |
| `Tulang` → `trash_bone.png` | `GelasPlastik` → `trash_cup.png` |
| `Roti` → `trash_bread.png` | `Paku` → `trash_nail.png` |
| `Keju` → `trash_chese.png` | `KantongPlastik` → `trash_plastic.png` |

Kardus dimasukkan ke anorganik mengikuti ikon "KERTAS" pada gambar tong biru. Tulisan ORGANIK/ANORGANIK sudah tercetak pada gambar tong, sehingga label teks tambahan tidak diperlukan. Musik latar di `assets/Audio/` belum dipakai di Modul 2; baru diputar lewat aturan di Modul 3.

> **Catatan untuk pengampu (3 Desember 2026):** gambar tong, latar, ubin, dan panel diolah asisten dari berkas pengguna (dulu di folder `siap_pakai/`, kini disusun pengguna ke `Background/` dan `Tempat Sampah/`): 6 gambar tong dihapus latar hitamnya, dipotong dengan bingkai yang sama (agar tong tidak bergeser saat animasi), lalu diperkecil ke 160 × 252 px; `latar_langit.png` = kolom ke-4 (abu-abu) `Background_tileset.png` diperbesar 6× lalu diulang mendatar; `tile_tanah.png` = ubin oranye bergelombang tileset diperbesar 4×; `panel_hud.png` = panel putih bersudut lengkung buatan asisten. Berkas sumber tong 2048 px dan `Background_tileset.png` tidak lagi disertakan di folder aset. `Backsound Brainfruits2.mp3` identik dengan `Backsound Brainfruits.mp3` sehingga tidak dimasukkan ke ZIP.

### D.2 Tujuh Tahap
1. **Proyek & *scene***: *New empty project* `EcoSort2D`, 1280 × 720, *No changes to the game size*, tiga *scene*, *start scene* = `GameplayScene`.
2. **Lapisan**: tambah `UILayer` & `BackgroundLayer`; urutan `UILayer` → *Base layer* → `BackgroundLayer`.
3. **Latar & lantai**: `LatarTaman` (gambar `latar_langit.png`; nama objek tetap agar sama dengan Modul 3–5) di `BackgroundLayer` (0, 0, 1280 × 720) lalu kunci lapisan; `LantaiTanah` (*Tiled Sprite*) di (0, 620), 1280 × 100, Z 10.
4. **Objek arena**: `TongOrganik` (200, 388), `TongAnorganik` (920, 388), 160 × 252, Z 20, animasi `Idle` (1 gambar) dan `Terbuka` (2 gambar `buka_1` → `buka_2`, *Loop* mati), area sentuh dirapikan ke badan tong; `ItemSampah` (590, 120), Z 30, animasi wajib `Apel`/`Daun`/`BotolPlastik` (+7 opsional); `EfekBenar` (lingkaran kuning, *Tank* 30, *Flow* -1, ± 0.7 detik) di mulut `TongOrganik` (280, 420), Z 40.
5. **Papan skor** (`UILayer`): `PanelHUD` (30, 20), 520 × 70, margin 16, Z 100; `TextScore` (50, 38), `TextLife` (210, 38), `TextWaktu` (370, 38) ukuran 24 tebal, Z 110; `TextPetunjuk` (580, 38) ukuran 20, Z 110.
6. **`MenuScene`**: `TextJudul` "EcoSort: Petualangan Pilah Sampah" (ukuran 40); `BtnMulai` (*Panel Sprite*, 240 × 72, di 520, 400) + `TextMulai` "Mulai" (ukuran 28, Z lebih besar). `GameOverScene` dibiarkan kosong.
7. ***Preview* & simpan** (Ctrl+S); jangan memindahkan folder `assets/`.

### D.3 Tabel Master `GameplayScene` (11 objek)

| Objek | Jenis | X, Y | Ukuran | Lapisan | Z |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `LatarTaman` | *Sprite* | 0, 0 | 1280 × 720 | `BackgroundLayer` | 1 |
| `LantaiTanah` | *Tiled Sprite* | 0, 620 | 1280 × 100 | `BaseLayer` | 10 |
| `TongOrganik` | *Sprite* | 200, 388 | 160 × 252 | `BaseLayer` | 20 |
| `TongAnorganik` | *Sprite* | 920, 388 | 160 × 252 | `BaseLayer` | 20 |
| `ItemSampah` | *Sprite* | 590, 120 | mengikuti gambar (70–133 px) | `BaseLayer` | 30 |
| `EfekBenar` | *Particle Emitter* | 280, 420 (uji) | bawaan | `BaseLayer` | 40 |
| `PanelHUD` | *Panel Sprite* | 30, 20 | 520 × 70 | `UILayer` | 100 |
| `TextScore` | *Text* | 50, 38 | otomatis | `UILayer` | 110 |
| `TextLife` | *Text* | 210, 38 | otomatis | `UILayer` | 110 |
| `TextWaktu` | *Text* | 370, 38 | otomatis | `UILayer` | 110 |
| `TextPetunjuk` | *Text* | 580, 38 | otomatis | `UILayer` | 110 |

### D.4 Kendala Umum
1. Skor tidak terlihat → teks belum di `UILayer`.
2. Lantai kabur/melar → buat ulang dengan *Tiled Sprite*.
3. Sudut papan skor gepeng → margin `PanelHUD` = 16.
4. Latar ikut tergeser → kunci `BackgroundLayer`.
5. Gambar gepeng → ulangi sambil menahan Shift atau isi *Width/Height* sesuai tabel.
6. Kilau tidak meletus → periksa *Tank* 30, *Flow* -1, dan salinannya ada di kanvas.
7. Tong tampil dengan kotak hitam → gambar yang dipakai bukan dari paket aset; ganti dengan versi di `assets/Tempat Sampah/`.

---

## Bagian E: Evaluasi dan Ceklis Mandiri Modul 2

### E.1 Kuis Berbobot
`kuis_modul2.txt` — 25 soal pilihan ganda (Unit 2.1: 9, Unit 2.2: 6, Unit 2.3: 5, Unit 2.4: 5). Kisi-kisi, kunci, dan pembahasan ada di `kisi_kisi_asesmen_modul2.md`. Semua soal hanya menguji materi wajib di atas; topik pengayaan tidak diujikan.

### E.2 Ceklis Siap Masuk Modul 3 (*self-check*, tidak diunggah)
1. Akun GDevelop dibuat; resolusi 1280 × 720 dengan *No changes to the game size*; aset di `assets/`.
2. Tiga *scene*; `GameplayScene` sebagai *start scene*; `MenuScene` berisi judul dan `BtnMulai`.
3. Lapisan `UILayer` → *Base layer* → `BackgroundLayer` (terkunci).
4. `LatarTaman` menutup layar; `LantaiTanah` *Tiled Sprite* tajam.
5. Nama animasi tong dan sampah persis; area sentuh tong rapi; `EfekBenar` meletus sekali.
6. `PanelHUD` (margin 16) dan empat objek teks di `UILayer`, huruf ≥ 20 px, kontras.
7. *Preview* sesuai tabel master; proyek tersimpan.

---

## Lampiran: Pengayaan di Luar Cakupan Wajib (Tidak Diujikan)

Disebut singkat di akhir Unit 2.2 dan 2.3 agar peserta tahu keberadaannya. Rincian lengkap versi sebelum revisi tersedia di arsip.

| Topik | Kegunaan | Rujukan |
| :--- | :--- | :--- |
| *Tilemap* | Peta berpetak untuk labirin/peta jelajah | wiki.gdevelop.io/gdevelop5/objects/tilemap/ |
| *2D Light* & *Light Obstacle* | Simulasi terang-gelap/bayangan | wiki.gdevelop.io/gdevelop5/objects/ |
| *Custom points*, pewarnaan, *blend mode* | Pengaturan *Sprite* lanjutan | wiki.gdevelop.io/gdevelop5/objects/sprite/ |
| *BBText*, *Bitmap Text* | Teks multi-gaya; huruf piksel retro | wiki.gdevelop.io/gdevelop5/objects/ |
| *Slider*, *Resource Bar*, tombol *Asset Store* | Komponen UI siap pakai | wiki.gdevelop.io/gdevelop5/objects/ |
| *Text Input* | Kotak isian jawaban | Dibahas langsung di Modul 4 (kuis isian) |
| Instalasi Linux/seluler, *package name*, mode resolusi lain, *pixel art* | Kebutuhan khusus perangkat/gaya visual | wiki.gdevelop.io/gdevelop5/getting_started/ |

---

## Catatan Transparansi Sumber

* **Dokumentasi resmi GDevelop 5** (`wiki.gdevelop.io`): instalasi, pembuatan proyek, properti game, *scene*, panel kerja, *layers*, *Sprite* (animasi, *Loop*, *collision mask*), *Tiled Sprite*, *Text*, *Panel Sprite* (margin 9 bagian), serta *Particle Emitter* (*Tank*; *Flow* bernilai -1 = semua partikel sekaligus, diverifikasi 3 Desember 2026). Gambar tangkapan layar pada HTML ditautkan langsung dari wiki resmi.
* **Belum diverifikasi ulang pada revisi ini**: label persis tombol akun di layar beranda, nama isian "masa hidup partikel" (*lifetime/lifespan*), dan perilaku objek *Text* saat kalimat panjang. Materi sengaja memakai deskripsi umum dan catatan "nama tombol dapat sedikit berbeda antarversi".
* **Aset**: gambar sampah, tong, dan tileset berasal dari folder `assets/` yang disiapkan pengguna; tong, latar, ubin, dan panel diolah asisten (lihat D.1). Lisensi/asal gambar asli dan musik "Brainfruits" belum dicatat.
* **Adaptasi instruksional**: analogi kelas, struktur folder, nama dan koordinat objek *EcoSort*, pola tombol "papan + label", tiga aturan UI, ukuran tombol 48 × 48 px, serta kendala umum.
* **Konteks proyek**: `MEMORY.md` Bagian 7 (ringkasan GDevelop terverifikasi pengguna), Bagian 10 (silabus), dan Bagian 11 (*EcoSort*).

---

## Daftar Referensi Utama Modul 2

1. **GDevelop Documentation — Overview.** https://wiki.gdevelop.io/gdevelop5/
2. **GDevelop Documentation — Getting Started.** https://wiki.gdevelop.io/gdevelop5/getting_started/
3. **GDevelop Documentation — Basic Game Making Concepts.** https://wiki.gdevelop.io/gdevelop5/tutorials/basic-game-making-concepts/
4. **GDevelop Documentation — Objects (Sprite, Tiled Sprite, Particles Emitter, Text, Panel Sprite).** https://wiki.gdevelop.io/gdevelop5/objects/
5. **Ridoi, M. (2018).** *Cara Mudah Membuat Game Edukasi dengan Construct 2.* (Diadaptasi: penataan aset, penamaan objek, penguncian lapisan latar, animasi, *collision mask*.)
6. **Plass, J. L., Homer, B. D., & Kinzer, C. K. (2015).** Foundations of game-based learning. *Educational Psychologist, 50*(4), 258–283. (Landasan antarmuka yang tidak membebani perhatian siswa.)
