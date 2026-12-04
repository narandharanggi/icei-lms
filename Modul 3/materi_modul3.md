# Materi Modul 3: Logika Permainan No-Code (Event System dan Mekanika Interaksi)

Terakhir diperbarui: 26 November 2026 (Asia/Jakarta).  
Bagian dari: **Silabus Microcredential — Pengembangan Game Edukatif Berbasis GDevelop (5 Modul)**.  
Sasaran audiens materi: Guru, dosen, pengembang instruksional, dan mahasiswa tingkat pemula yang telah menata panggung visual, lapisan (*layers*), objek 2D, dan UI pada Modul 2 serta siap menghidupkan mekanika interaksi permainan secara *no-code* menggunakan **Event System** di **GDevelop 5**.

---

## Ringkasan Modul 3

* **Tujuan Modul**: Mengimplementasikan dinamika dan interaktivitas permainan melalui pemrograman visual berbasis kejadian (*events*) tanpa menuliskan teks kode pemrograman.
* **Progresi Bloom (revisi 4 Desember 2026)**: Capaian 01–04 berlevel C3 (menerapkan); ditambah **Capaian 05 (C4): Mendiagnosis aturan yang tidak berjalan** melalui urutan periksa 5 langkah (kondisi, objek terpilih, urutan, pengulangan, ejaan) dan 3 gejala latihan pada `materi_modul3_sub4_ecosort.html` bagian 06.
* **Pokok Bahasan**:
  1. **Prinsip Dasar *Event System***: Pola sebab-akibat *Conditions* (*If*) dan *Actions* (*Then*), siklus eksekusi *engine* dari atas ke bawah (*top-to-bottom*) setiap *frame* (60 FPS), konjungsi logika multi-kondisi, mekanisme seleksi instans (*Object Picking*), serta proteksi anti-duplikasi **`Trigger once while true`**.
  2. **Pemicu & Aksi Adegan (*Scene Triggers & Input*)**: Inisialisasi saat awal adegan (*At the beginning of the scene*), pengendalian kamera (*camera position* & *camera zoom*), pemicu input *keyboard* serta kursor/layar sentuh (*Mouse and touch*), dan deteksi tabrakan (*Collision*).
  3. **Struktur Alur Bertingkat**: Percabangan logika dengan ***Sub-events***, penggunaan kejadian tanpa kondisi (***unconditioned events***) untuk instruksi kontinu, serta perulangan aksi menggunakan blok ***For each object*** dan ***Repeat***.
  4. **Sistem Gerak & Fisika Terapan**: Penerapan gaya dorong instan (***instant force***) maupun permanen (***permanent force***) pada sumbu koordinat `X/Y` serta berbasis sudut (*angle*), penghentian gaya, dan pengendalian rotasi sudut objek.
  5. **Manajemen & Modularitas Logika**: Merapikan lembar kerja menggunakan ***Event Groups***, mendokumentasikan niat pedagogis dengan ***Comments***, serta memanfaatkan ***External Events*** (via blok *Link*) agar logika inti dapat dipakai ulang di berbagai *scene*.
  6. **Penerapan Studi Kasus Berkesinambungan Modul 3**: Membangun *Event Sheet* modular untuk menghidupkan proyek **"EcoSort: Game Pilah Sampah"** (melanjutkan `GameplayScene` dari Modul 2).
* **Keterkaitan dengan Tugas 2 (Modul 2 & 3)**: Pada silabus 5 modul, **Tugas 2** adalah *Pembuatan prototipe mekanika interaksi dasar (arena level 2D, sprite beranimasi, dan logika event sheet modular)*. Jika Modul 2 menyelesaikan **Tahap 1** (panggung visual, *layers*, objek 2D, dan UI), maka Modul 3 menyelesaikan **Tahap 2 sekaligus menuntaskan Tugas 2 secara utuh**: panggung visual yang Anda susun kini bergerak, merespons input pemain, mendeteksi interaksi/tabrakan, dan tertata secara modular.

---

## Bagian A: Prinsip Dasar *Event System* dan Siklus Eksekusi GDevelop

*Sumber utama: Dokumentasi resmi **GDevelop 5** (Events Editor, Events, Conditions & Actions, Object Picking, Trigger Once, Sub-events, Loops, Forces, Event Groups, Comments, External Events), ringkasan terverifikasi **No-Code Game Logic** pada `MEMORY.md`, serta prinsip umpan balik pembelajaran **Plass, Homer, & Kinzer (2015)**.*

Pada Modul 2, Anda telah berhasil membangun panggung visual: menata kanvas resolusi `1280 × 720`, membagi tiga lapisan kerja (`BackgroundLayer`, `BaseLayer`, `UILayer`), serta menempatkan objek-objek 2D dan antarmuka (UI). Namun, saat Anda menekan tombol **Preview (▶)**, panggung tersebut masih pasif. Sampah belum bergerak jatuh, tong belum bereaksi saat disentuh, dan tombol belum memicu respons apa pun.

Pada Bagian A ini, Anda akan mempelajari bagaimana cara kerja **Event System** (Sistem Peristiwa) di GDevelop 5 secara menyeluruh sebagai peta fondasi Modul 3. GDevelop tidak menggunakan kode teks rumit seperti C++, C#, atau JavaScript untuk menggerakkan game, melainkan menggunakan sistem visual berbasis logika **Sebab–Akibat (*Cause and Effect*)**. Anda akan mendalami bagaimana lembar peristiwa (*Event Sheet*) dibaca oleh komputer dari atas ke bawah 60 kali setiap detik, bagaimana komputer memilih objek tertentu di layar (*Object Picking*), mengenal seluruh blok kendali inti (*Trigger once*, *Sub-events*, perulangan, gaya gerak, hingga tata kelola *Event Groups* & *External Events*), serta melihat penerapannya pada **EcoSort** dan contoh lintas mata pelajaran **MathArcher** sebelum mendalami tiap aspek teknis pada Bagian B–E.

---

### 1. Anatomi Peristiwa: Kolom Kondisi (*IF*) & Kolom Aksi (*THEN*)

#### 1.1 Konsep Inti & Analogi Pedagogis
Bagi pendidik, cara termudah memahami *Event System* adalah dengan mengibaratkannya sebagai **Kontrak Belajar di Kelas**:

> *"**JIKA (Condition)** bel istirahat berbunyi DAN siswa telah mengumpulkan tugas, **MAKA (Action)** siswa diperbolehkan keluar kelas."*

Sebuah blok peristiwa (*event*) di GDevelop terdiri atas dua bagian utama:
1. **Conditions (Kondisi / Syarat)**: Berada di kolom sebelah **kiri**. Ini adalah pertanyaan yang diajukan komputer: *"Apakah syarat ini sedang terpenuhi?"*
2. **Actions (Aksi / Konsekuensi)**: Berada di kolom sebelah **kanan**. Ini adalah instruksi yang akan dijalankan komputer jika (dan hanya jika) seluruh syarat di kolom kiri bernilai benar (*True*).

```text
┌───────────────────────────────────────┬───────────────────────────────────────┐
│         CONDITIONS (SYARAT)           │            ACTIONS (AKSI)             │
│               [ JIKA ]                │               [ MAKA ]                │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ • Syarat A terpenuhi?                 │ ➔ Jalankan Perintah 1                 │
│ • Syarat B terpenuhi?                 │ ➔ Jalankan Perintah 2                 │
│ (Semua syarat harus bernilai TRUE)    │                                       │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

Jika kolom kondisi dibiarkan kosong, komputer menganggap syarat tersebut selalu terpenuhi (*Always True*), sehingga aksinya akan dieksekusi terus-menerus tanpa henti pada setiap bingkai waktu (*frame*).

#### 1.2 Logika Multi-Kondisi: *AND*, *Invert (NOT)*, dan *OR*
Dalam merancang aturan pembelajaran, satu syarat sering kali belum cukup. GDevelop menyediakan kombinasi logika berikut:

| Operator Logika | Cara Memasang di GDevelop | Arti Logika | Contoh Kasus Game Edukatif |
| :--- | :--- | :--- | :--- |
| **AND (Bawaan)** | Tambahkan beberapa kondisi secara berurutan pada satu blok event yang sama. | **Semua** kondisi harus benar bersamaan agar aksi berjalan. | *Kursor berada di atas `KartuSoal`* **DAN** *tombol kiri mouse sedang ditekan*. |
| **NOT (*Invert Condition*)** | Aktifkan saklar **Invert condition** (ikon panah berlawanan merah) pada suatu kondisi. | Membalik kondisi menjadi **kebalikannya** (*tidak sedang terjadi*). | `ItemSampah` **TIDAK** sedang bertabrakan dengan `LantaiTanah`. |
| **OR** | Buka *Other conditions* → *Advanced* → blok **Or**, lalu masukkan sub-kondisi di dalamnya. | Cukup **salah satu** kondisi benar agar aksi berjalan. | *Tombol `Right` ditekan* **ATAU** *tombol `D` ditekan* (mendukung kebiasaan kontrol siswa). |

---

### 2. Siklus Eksekusi Mesin: Alur *Top-to-Bottom* & 60 Frame per Detik (60 FPS)

#### 2.1 Konsep Inti & Siklus Permainan (*The Game Loop*)
Game komputer pada dasarnya adalah ilusi optik seperti buku animasi lipat (*flipbook*). Layar komputer diperbarui sebanyak **60 kali dalam satu detik (60 Frames Per Second / FPS)**. Artinya, setiap **16,6 milidetik**, GDevelop membaca seluruh lembar peristiwa Anda dari baris paling atas hingga baris paling bawah.

```text
                  WAKTU: 1 DETIK (BERULANG SEBANYAK 60 KALI)
    ┌─────────────────────────────────────────────────────────────────┐
    │  Frame 1 (0.016 dtk)  ➔  Frame 2 (0.033 dtk)  ➔  ... ➔ Frame 60 │
    └─────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
        ┌────────────────────────────────────────────────────────┐
        │  BACA EVENT SHEET (DARI ATAS KE BAWAH / TOP-TO-BOTTOM) │
        │  1. Baca Event Baris 1 ➔ Cek Syarat ➔ Eksekusi Aksi    │
        │  2. Baca Event Baris 2 ➔ Cek Syarat ➔ Eksekusi Aksi    │
        │  3. Baca Event Baris 3 ➔ Cek Syarat ➔ Eksekusi Aksi    │
        │  4. Gambar ulang seluruh piksel di layar monitor       │
        └────────────────────────────────────────────────────────┘
```

#### 2.2 Mengapa Urutan Baris Sangat Krusial?
Karena komputer membaca dari atas ke bawah (*Order of Operations*), **urutan penempatan baris event menentukan hasil akhir**. Perhatikan jebakan logika berikut:

```text
KASUS URUTAN TERBALIK (BUG LOGIKA):
Baris 1: JIKA Tombol ditekan  ➔ Ubah warna Karakter menjadi MERAH
Baris 2: (Tanpa Syarat)       ➔ Ubah warna Karakter menjadi BIRU

HASIL: Karakter TIDAK AKAN PERNAH terlihat merah!
Meskipun Baris 1 sempat mengubah warna menjadi merah, sekian mikrodetik
kemudian Baris 2 menimpanya kembali menjadi biru sebelum layar sempat digambar.
```

Hal yang sama berlaku untuk urutan aksi di dalam satu blok: jika Anda meletakkan `Delete ItemSampah` di baris atas sebelum aksi membaca posisi `ItemSampah.X(), ItemSampah.Y()`, maka aksi di baris bawah akan kehilangan referensi objek yang sudah dihapus.

---

### 3. Mekanisme Penyaringan Objek Otomatis (*Object Picking*)

#### 3.1 Konsep Inti: Bagaimana GDevelop Mengetahui Objek yang Dimaksud?
Salah satu keunggulan terbesar GDevelop dibanding bahasa pemrograman konvensional adalah fitur **Object Picking (Penyaringan Objek Otomatis)**.

Bayangkan di arena permainan terdapat 10 apel yang berjatuhan. Ketika jari siswa menyentuh salah satu apel, bagaimana GDevelop tahu apel mana yang harus dihapus dan diberi skor, serta apel mana yang harus tetap meluncur?

> **Prinsip Object Picking**: Ketika sebuah objek disebutkan di dalam kolom **Conditions**, GDevelop secara otomatis menyaring (*filtering*) dan hanya memilih instans spesifik yang memenuhi kondisi tersebut. Semua aksi di kolom **Actions** pada baris yang sama (beserta *Sub-events* di bawahnya) **HANYA akan diterapkan pada instans yang lolos saringan tersebut**.

```text
   Kanvas Panggung:
   [Apel A (X: 100)]   [Apel B (X: 400)]   [Apel C (X: 800)]
                                ▲
                                │ Siswa menyentuh Apel B!
   Proses Object Picking:
   1. GDevelop mendeteksi sentuhan pada Apel B.
   2. Apel A dan Apel C dicoret sementara dari daftar operasi baris ini.
   3. Aksi "Delete Apel" HANYA menghapus Apel B. Apel A & C selamat.
```

> **Peringatan Pendidik**: Jika Anda meletakkan aksi `Delete ItemSampah` pada sebuah event yang kondisinya **tidak menyebut `ItemSampah` sama sekali** (misalnya kondisinya hanya `Space key is pressed`), maka *Object Picking* tidak menyaring instans tertentu—akibatnya **seluruh** instans `ItemSampah` di layar akan terhapus serentak!

#### 3.2 Panduan Langkah di Antarmuka GDevelop 5
1. Buka tab **GameplayScene (Events)** di samping tab kanvas.
2. Klik tombol **Add a new event** pada bilah alat atas (atau tekan pintasan `Shift + A`).
3. Pada baris baru, klik tautan **Add condition**.
4. Di panel pencarian sebelah kiri, cari nama objek: klik **ItemSampah**.
5. Pilih kategori kondisi: **Collision** → pilih **Collision** (*with another object*).
6. Pada kolom *Object*, pilih objek target: **TongOrganik**. Klik **OK**.
7. Sekarang klik tautan **Add action** di sebelah kanannya.
8. Pilih **ItemSampah** → cari tindakan **Delete an object**. Klik **OK**.

```text
VISUALISASI EVENT SHEET:
┌───────────────────────────────────────┬───────────────────────────────────────┐
│ CONDITIONS                            │ ACTIONS                               │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ The collision between ItemSampah and  │ Delete ItemSampah                     │
│ TongOrganik is true                   │                                       │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

*Hasil Operasional*: Hanya instans `ItemSampah` yang menabrak `TongOrganik` yang akan dihapus. Sampah lain yang masih melayang di atas layar tidak akan terpengaruh.

---

### 4. Kondisi Penjaga Mutlak: `At the beginning of the scene` & `Trigger once while true`

Dua kondisi ini adalah kondisi yang paling sering digunakan dalam perancangan game edukasi untuk mengendalikan frekuensi eksekusi aksi.

#### 4.1 Kondisi: `At the beginning of the scene` (Inisialisasi Awal)
* **Analogi Pedagogis**: Seperti guru yang menata meja, menyalakan proyektor, dan menuliskan tujuan pembelajaran di papan tulis **satu kali saja di awal jam pelajaran**, sebelum siswa masuk ke kelas.
* **Fungsi Teknis**: Kondisi ini hanya bernilai benar (*True*) pada **Frame ke-1** saat adegan dimuat ke memori, kemudian bernilai salah (*False*) untuk selamanya selama adegan tersebut berjalan.
* **Penggunaan Utama**:
  * Mengatur nilai awal teks UI (`TextScore`, `TextLife`).
  * Menyembunyikan objek tertentu (misal: menyembunyikan jendela umpan balik atau efek sebelum terjadi interaksi).
  * Mengatur posisi awal kamera, *camera zoom*, dan musik latar.

**Langkah Klik Antarmuka:**
1. Klik **Add condition** → pilih tab **Other conditions** (atau gunakan kotak pencarian).
2. Buka kategori **Scene** → pilih **At the beginning of the scene**. Klik **OK**.
3. Di kolom aksi sebelah kanan, tambahkan seluruh perintah penataan awal adegan.

#### 4.2 Kondisi: `Trigger once while true` (Pemicu Tunggal)
* **Analogi Pedagogis**: Bayangkan bel sekolah yang tombolnya ditekan terus oleh siswa yang jahil. Jika tidak ada aturan khusus, bel akan berdering meraung-raung tanpa henti selama tombol ditekan. `Trigger once` bertindak sebagai pemutus arus: *"Meskipun tombol kamu tahan terus selama 10 detik, bel HANYA berbunyi satu kali di detik pertama!"*
* **Masalah Tanpa `Trigger Once`**: Ingat bahwa komputer membaca event 60 kali per detik. Jika Anda membuat aturan:
  `JIKA ItemSampah menabrak TongOrganik ➔ Putar suara "Tring!" dan tambah Skor +10`
  Maka selama sampah tersebut bersentuhan dengan bibir tong selama 0,5 detik (30 frame), suara `"Tring!"` akan berbunyi tumpang tindih sebanyak 30 kali (*audio glitch*) dan skor akan melonjak `30 × 10 = +300`!
* **Fungsi Teknis**: Kondisi khusus dari kategori *Advanced* ini memaksa aksi hanya berjalan **satu kali saja** pada frame pertama saat syarat berubah dari *False* menjadi *True*. Aksi baru bisa berjalan lagi jika kondisi tabrakan sempat terputus (*False*) lalu terjadi tabrakan baru (*True* kembali).

**Langkah Klik Antarmuka:**
1. Pada baris event yang memeriksa benturan/sentuhan, klik **Add condition**.
2. Pilih tab **Other conditions** → kategori **Advanced** → klik **Trigger once while true**. Klik **OK**.
3. Letakkan kondisi ini di baris kondisi **paling bawah** pada blok tersebut.

```text
VISUALISASI EVENT SHEET:
┌───────────────────────────────────────┬───────────────────────────────────────┐
│ CONDITIONS                            │ ACTIONS                               │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ The collision between ItemSampah and  │ Play sound clink.wav                  │
│ TongOrganik is true                   │                                       │
│ Trigger once while true               │                                       │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

---

### 5. Kejadian Tanpa Syarat (*Unconditioned Events*) & Hierarki *Sub-Events*

#### 5.1 Kejadian Tanpa Syarat (*Unconditioned Events*)
Jika sebuah baris event tidak memiliki kondisi apa pun di kolom kiri, baris tersebut disebut **Unconditioned Event**. Aksi di sebelah kanannya akan dieksekusi terus-menerus sebanyak 60 kali per detik.

* **Penggunaan Terbaik**:
  * Memutar dekorasi kincir angin atau partikel latar belakang secara terus-menerus.
  * Menggerakkan kamera agar terus mengikuti karakter utama pada `BaseLayer`.
  * Menerapkan gaya gerak jatuh kontinu (*instant force*) pada benda yang meluncur turun.

#### 5.2 Hierarki Peristiwa Bercabang (*Sub-Events*)
* **Analogi Pedagogis**: Struktur klasifikasi materi (pohon konsep):
  * *Tingkat 1*: Jika hewan menyusui (Mamalia)…
    * *Cabang A*: Jika ia hidup di air → Paus.
    * *Cabang B*: Jika ia hidup di darat → Kuda.
* **Fungsi Teknis**: **Sub-Event** adalah baris peristiwa anak yang posisinya menjorok ke dalam (*indented*) di bawah peristiwa induk (*parent event*).
  * *Sub-event* **HANYA akan dibaca oleh komputer jika kondisi pada induknya bernilai BENAR**.
  * *Sub-event* mewarisi hasil saringan objek (*Object Picking*) dari induknya!

```text
                    [ EVENT INDUK (PARENT) ]
               "JIKA Siswa Mengklik Pilihan Jawaban"
                                │
                 (Hanya jika Induk Bernilai True)
                                │
         ┌──────────────────────┴──────────────────────┐
         ▼                                             ▼
  [ SUB-EVENT 1 ]                               [ SUB-EVENT 2 ]
  "JIKA Jawaban == Kunci Benar"                 "JIKA Jawaban != Kunci Benar"
  ➔ Beri Skor & Bintang                         ➔ Kurangi Nyawa & Munculkan Solusi
```

**Langkah Membuat Sub-Event di Antarmuka:**
1. Klik pada baris event induk yang ingin diberi cabang.
2. Pada bilah alat atas, klik ikon **Add a sub-event to the selected event** (atau klik kanan pada event induk → **Add sub-event**; pintasan bawaan `Shift + D`, dan daftar pintasan lengkap dapat diperiksa di *Preferences → Keyboard shortcuts*).
3. Baris baru akan muncul menjorok ke kanan di bawah event induk.

---

### 6. Loop Pengulangan Khusus: `For each object` & `Repeat`

Secara baku, aksi GDevelop berjalan sekali per siklus frame. Namun, terdapat skenario pembelajaran tertentu di mana Anda harus memanipulasi banyak objek satu per satu atau mengulang aksi sejumlah kali secara serentak.

#### 6.1 Peristiwa: `For each object` (Pemeriksaan Satu demi Satu)
* **Analogi Pedagogis**: Seorang guru yang sedang membagikan lembar soal di kelas. Guru tersebut tidak melempar tumpukan kertas ke udara, melainkan mendatangi **setiap anak satu per satu**: *"Untuk setiap siswa, periksa apakah mejanya sudah bersih; jika bersih, berikan lembar kerja."*
* **Fungsi Teknis**: Peristiwa ini mengulang pembacaan aksi untuk **setiap instans objek** yang ada di panggung secara individual dan independen.
* **Kapan Harus Digunakan?**: Ketika Anda memiliki banyak objek serupa di layar (misal: 10 butir sampah berjatuhan secara acak) dan masing-masing butir sampah harus memiliki perilaku mandiri (misalnya: jika sampah tertentu mencapai dasar tanah `Y > 620`, hanya sampah tersebut yang berubah animasi menjadi `"Membusuk"` atau memunculkan efek pada koordinatnya sendiri).

**Langkah Klik Antarmuka:**
1. Klik tombol **`+` / panah kecil** (*Add another type of event*, pintasan `Shift + W`) di samping tombol *Add event* pada bilah alat atas.
2. Pilih **For each object**.
3. Di kolom *For each instance of this object*, ketik dan pilih: `ItemSampah`.

```text
VISUALISASI EVENT SHEET:
┌───────────────────────────────────────┬───────────────────────────────────────┐
│ FOR EACH INSTANCE OF ItemSampah       │ ACTIONS                               │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ CONDITIONS                            │                                       │
│ The Y position of ItemSampah is > 620 │ Change the animation of ItemSampah to │
│                                       │ "Membusuk"                            │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

#### 6.2 Peristiwa: `Repeat` (Pengulangan Terjadwal Sejumlah *N* Kali)
* **Analogi Pedagogis**: Perintah guru saat olahraga: *"Lompat di tempat sebanyak 5 kali!"*
* **Fungsi Teknis**: Mengulang pengeksekusian seluruh aksi di dalamnya sebanyak angka bulat `N` yang ditentukan secara instan dalam 1 frame yang sama.
* **Contoh Penerapan Edukatif**: Pada game Matematika Perkalian, jika siswa berhasil menyelesaikan soal `3 × 4`, gunakan blok `Repeat (12 times)` untuk memunculkan 12 koin emas yang berhamburan dari peti harta karun secara berurutan.

---

### 7. Pengantar Mekanika Gaya Gerak: *Instant Force* vs. *Permanent Force*

Dalam game edukasi 2D, Anda sering kali harus menggerakkan benda (misal: sampah yang meluncur ke bawah, mobil simulasi fisika yang melaju, atau planet yang mengitari matahari). GDevelop menyediakan sistem gaya gerak bawaan tanpa koding rumit melalui perintah **Add a force** (dibahas lebih rinci beserta rotasi dan koordinat pada **Bagian D**).

Terdapat dua tipe gaya yang wajib dipahami perbedaannya:

```text
┌───────────────────────────────────────┬───────────────────────────────────────┐
│     INSTANT FORCE (GAYA INSTAN)       │    PERMANENT FORCE (GAYA PERMANEN)    │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ • Berlaku HANYA untuk 1 frame (1/60   │ • Benda terus bergerak selamanya      │
│   detik).                             │   dengan kecepatan tersebut hingga    │
│ • Otomatis hilang di frame berikutnya.│   ada perintah penghenti/gaya lain.   │
│ • Wajib ditaruh pada event yang       │ • Cukup dipanggil SATU KALI saja      │
│   berjalan terus-menerus (Uncondi-    │   (misal saat objek baru diciptakan   │
│   tioned atau Input ditahan).         │   atau bersama Trigger once).         │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

#### 7.1 Parameter Gaya Gerak
Saat menambahkan aksi gaya, GDevelop menyediakan dua metode penentuan arah utama:
1. **Add a force (Angle)**: Menggunakan sudut derajat (*Angle*) dan kecepatan (*Speed* dalam piksel per detik).
   * Sudut `90°` = Jatuh lurus ke **BAWAH**.
   * Sudut `270°` = Meluncur lurus ke **ATAS**.
   * Sudut `0°` = Meluncur lurus ke **KANAN**.
   * Sudut `180°` = Meluncur lurus ke **KIRI**.
2. **Add a force (X, Y components)**: Menggunakan nilai kecepatan sumbu horizontal (`X`) dan vertikal (`Y`).
   * Contoh: Gaya `X = 0`, `Y = 150` piksel/detik berarti objek meluncur ke bawah dengan kecepatan tetap.

---

### 8. Pengantar Tata Kelola Logika Besar: *Event Groups*, *Comments*, & *External Events*

Ketika game edukatif Anda mulai memiliki puluhan hingga ratusan baris event, *Event Sheet* dapat berubah menjadi labirin yang membingungkan jika tidak dikelola secara disiplin. GDevelop menyediakan tiga instrumen tata kelola (diperdalam cara penerapannya pada **Bagian E**):

#### 8.1 *Event Groups* (Grup Peristiwa)
* **Fungsi**: Membungkus sekumpulan baris event yang memiliki tema fungsi yang sama ke dalam satu folder berwarna yang dapat diciutkan (*collapsed*) atau dibentangkan (*expanded*).
* **Contoh Pengelompokan Proyek Edukasi**:
  * `[GROUP] Inisialisasi Layar & Musik Awal`
  * `[GROUP] Mekanika Jatuh & Gerak Sampah`
  * `[GROUP] Deteksi Tabrakan Tong & Penilaian`
  * `[GROUP] Kontrol Tombol Antarmuka (UI)`
* **Langkah Klik Antarmuka**:
  1. Klik tombol **`+` / panah kecil** di samping tombol *Add event* pada bilah alat atas → pilih **Event Group**.
  2. Klik pada teks nama grup dan ketikkan label fungsi yang jelas.
  3. Seret baris-baris event terkait ke bawah judul grup tersebut hingga garis tepi biru bergeser menjorok ke dalam.

#### 8.2 *Comments* (Catatan Kaki Perancang)
* **Fungsi**: Kotak teks catatan tempat menuliskan dokumentasi pengingat bagi diri sendiri atau rekan guru sesama pengembang. Komputer akan mengabaikan kotak komentar ini sepenuhnya saat game dijalankan.
* **Manfaat**: Menjelaskan alasan pedagogis di balik sebuah formula angka, misalnya:
  `// CATATAN: Kecepatan jatuh diatur 100 px/dtk agar siswa kelas 1 SD memiliki waktu baca 4 detik sebelum sampah menyentuh lantai.`

#### 8.3 *External Events* & *Link* (Peristiwa Eksternal)
* **Analogi Pedagogis**: Seperti membuat silabus terpusat atau papan pengumuman induk di lobi sekolah. Daripada menulis ulang aturan tata tertib di setiap ruang kelas (*scene*), cukup buat satu papan pengumuman induk lalu pasang tautan (*Link*) di setiap kelas menuju papan tersebut.
* **Fungsi Teknis**: Memisahkan lembar *event sheet* menjadi berkas mandiri di luar *Scene*, lalu menghubungkannya ke `GameplayLevel1`, `GameplayLevel2`, dan `GameplayLevel3` menggunakan satu baris perintah bernama **Link**.
* **Keuntungan**: Jika ada perbaikan rumus evaluasi materi, Anda **hanya perlu mengubah 1 berkas *External Events* saja**, dan seluruh level game otomatis ikut terbarukan!
* **Langkah Membuat External Event**:
  1. Buka **Project Manager** → klik menu **External events** → pilih **Add external events**.
  2. Beri nama deskriptif tanpa spasi, misalnya: `LogikaGlobalPilahSampah`.
  3. Buka berkas tersebut, lalu pilih adegan rujukan (*Associated scene*: `GameplayScene`).
  4. Tulis logika permainan di dalam lembar ini.
  5. Kembali ke `GameplayScene (Events)`, klik tombol **`+` / panah samping *Add event*** → pilih **Link**, lalu ketik/pilih `LogikaGlobalPilahSampah`.

---

### 9. Ilustrasi Penerapan Konkret: *EcoSort* & Lintas Mata Pelajaran

Mari kita lihat bagaimana seluruh konsep fondasi di atas bekerja pada dua skenario nyata: proyek berkesinambungan kita (**EcoSort**) dan satu contoh lintas mata pelajaran (**Matematika SD**).

#### 9.1 Penerapan Awal pada Proyek *"EcoSort: Game Pilah Sampah"*
**Skenario Logika:**
1. Saat adegan pertama kali dimulai, atur teks awal `TextScore`/`TextLife` dan sembunyikan objek efek awal jika belum dibutuhkan.
2. Buat `ItemSampah` meluncur jatuh secara alami menuju `LantaiTanah` menggunakan *Instant Force*.
3. Saat `ItemSampah` menyentuh `TongOrganik`, periksa pada *Sub-event* apakah animasinya `"Apel"` (atau penanda jenis `"Organik"`). Jika benar, tampilkan/munculkan efek `EfekBenar` di posisi tong lalu hapus `ItemSampah` tersebut.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] INISIALISASI PANGGUNG DAN STATUS AWAL                                          │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ At the beginning of the scene             │ Hide EfekBenar                             │
│                                           │ Change the text of TextScore: = "Skor: 0"  │
│                                           │ Change the text of TextLife: = "Nyawa: 3"  │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] MEKANIKA GRAVITASI MELUNCUR ALAMI                                              │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ (No conditions)                           │ Add to ItemSampah an instant force of      │
│                                           │ 0 px/s on X and 120 px/s on Y              │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] DETEKSI PEMILAHAN BENAR (ORGANIK)                                              │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ (Induk mendeteksi tabrakan fisik)          │
│ TongOrganik is true                       │                                            │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [SUB-EVENT 1: CEK JENIS SAMPAH]     │ │   │ Show EfekBenar                       │ │
│   │ The animation of ItemSampah is      │ │   │ Put EfekBenar at X: TongOrganik.X(), │ │
│   │ "Apel"                              │ │   │               Y: TongOrganik.Y()     │ │
│   │ Trigger once while true             │ │   │ Delete ItemSampah                    │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

*(Catatan praktik: Untuk `EfekBenar` bertipe **Particle Emitter**, pada praktik penuh di Bagian F kita juga akan memakai aksi `Create object EfekBenar` di posisi sampah agar partikel bintang terpancar segar pada setiap pemilahan yang benar.)*

#### 9.2 Penerapan Lintas Mata Pelajaran: *"MathArcher: Panah Pecahan Senilai"* (Matematika SD)
**Skenario Kasus:** Siswa mengarahkan busur panah untuk menembak balon angka di udara yang memiliki nilai pecahan senilai dengan `1/2` (misalnya balon `2/4` atau `5/10`).

* **Objek**: `AnakPanah`, `BalonPecahan` (memiliki animasi/label teks pecahan), `PapanTarget`.
* **Logika**:
  * Ketika tombol `Space` ditekan (sekali jalan via `Trigger once while true`), dorong `AnakPanah` ke kanan (`0°`) menggunakan ***Permanent Force***.
  * Ketika `AnakPanah` menabrak `BalonPecahan`, saring instans balon yang tertabrak (*Object Picking*), hapus `AnakPanah`, lalu evaluasi pada *Sub-event* apakah balon tersebut pecahan senilai (`"DuaPerEmpat"`). Jika benar, ganti animasi balon menjadi `"PecahMeletus"`.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] KONTROL TEMBAKAN BUSUR PANAH                                                   │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Space key is pressed                      │ Add to AnakPanah a permanent force,        │
│ Trigger once while true                   │ angle: 0 degrees, speed: 400 px/s          │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] EVALUASI LOGIKA PECAHAN SENILAI                                                │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between AnakPanah and       │ Delete AnakPanah                           │
│ BalonPecahan is true                      │ (Lanjutkan ke evaluasi sub-event)          │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [SUB-EVENT: VALIDASI MATEMATIKA]    │ │   │                                      │ │
│   │ The animation of BalonPecahan is    │ │   │ Change animation of BalonPecahan to  │ │
│   │ "DuaPerEmpat"                       │ │   │ "PecahMeletus"                       │ │
│   │ Trigger once while true             │ │   │ (Umpan Balik: Kognisi Tervalidasi)   │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 10. Panduan Pemecahan Masalah Pemula (*Troubleshooting* Bagian A)

Berikut lima galat paling umum yang dialami perancang game pemula pada tahap logika dasar beserta solusinya:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│              5 GEJALA BUG LOGIKA NO-CODE & CARA MENYELESAIKANNYA                       │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Suara Berdering 60x / Nilai Melonjak ──► Pasang kondisi "Trigger once while true"   │
│ 2. Semua Objek Terhapus Bersamaan       ──► Pastikan ada kondisi penyaring (Picking)   │
│ 3. Objek Berhenti Bergerak Mendadak     ──► Ubah Instant Force menjadi Permanent Force │
│ 4. Aksi Awal Terulang Terus Menerus     ──► Bungkus dengan "At the beginning of scene" │
│ 5. Perintah di Baris Bawah Tidak Jalan  ──► Cek urutan Top-to-Bottom & Sub-event parent│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Kasus 1 — Suara Tabrakan Berdering Bising & Skor Menambah Ratusan Poin Seketika**:
   * *Gejala*: Saat apel menyentuh tong sampah, suara efek meledak-ledak memekakkan telinga dan skor langsung melonjak dari `0` menjadi `420`.
   * *Akar Penyebab*: Peristiwa tabrakan dibaca 60 frame per detik tanpa pembatas frekuensi.
   * *Solusi*: Tambahkan kondisi `Trigger once while true` di baris terbawah blok kondisi tabrakan tersebut.
2. **Kasus 2 — Menabrak Satu Apel, tetapi Seluruh Apel di Layar Ikut Terhapus**:
   * *Gejala*: Siswa memilah satu buah sampah, tetapi seluruh sampah lain yang masih melayang ikut lenyap secara misterius.
   * *Akar Penyebab*: Perintah `Delete ItemSampah` diletakkan pada baris event yang tidak memiliki relasi kondisi dengan `ItemSampah` (kegagalan *Object Picking*), sehingga GDevelop menerapkannya ke semua instans di *scene*.
   * *Solusi*: Pastikan kondisi di kolom kiri secara eksplisit menyebut `ItemSampah` yang berinteraksi (misalnya: *Collision between ItemSampah and TongOrganik*).
3. **Kasus 3 — Benda Hanya Bergerak Sejauh 1 Piksel lalu Diam Membatu**:
   * *Gejala*: Siswa menekan tombol tembak panah, panah maju sedikit sekali lalu berhenti melayang di udara.
   * *Akar Penyebab*: Perancang menggunakan aksi **Instant Force** di bawah kondisi pemicu tunggal (`Trigger once`). Gaya instan hanya bekerja selama 1/60 detik lalu padam.
   * *Solusi*: Ganti aksi menjadi **Permanent Force** jika ingin benda meluncur mandiri terus-menerus (sampai `Stop the object` dipanggil), atau hapus `Trigger once` jika benda digerakkan selama tombol keyboard ditahan.
4. **Kasus 4 — Teks Nilai Awal Kembali Me-reset Diri Terus-Menerus**:
   * *Gejala*: Skor sudah bertambah, tetapi seketika kembali bernilai `Skor: 0`.
   * *Akar Penyebab*: Perintah `Change the text of TextScore = "Skor: 0"` diletakkan pada baris tanpa syarat (*Unconditioned Event*), sehingga dieksekusi ulang setiap frame.
   * *Solusi*: Pindahkan baris pengaturan teks awal tersebut ke dalam blok kondisi **`At the beginning of the scene`**.
5. **Kasus 5 — Sub-Event Tidak Pernah Berjalan Sama Sekali**:
   * *Gejala*: Logika pemeriksaan animasi/jenis jawaban benar di *sub-event* tidak pernah merespons apa pun.
   * *Akar Penyebab*: Kondisi pada *Parent Event* (induknya) bernilai salah (*False*), sehingga komputer melewati seluruh anak cabang di bawahnya.
   * *Solusi*: Periksa kembali kondisi induknya, cek *Custom Collision Mask* pada objek, lalu uji lewat *Preview* untuk memastikan kondisi induk benar-benar terpicu terlebih dahulu.

---

### 11. Tabel Ringkasan Cepat Konsep *Event System* GDevelop

| Komponen Logika | Kategori di Antarmuka | Kapan Digunakan dalam Desain Game Edukatif? |
| :--- | :--- | :--- |
| **Conditions** | Kolom Kiri Event | Menentukan kriteria keberhasilan siswa atau prasyarat aksi belajar (*AND / NOT / OR*). |
| **Actions** | Kolom Kanan Event | Memberikan konsekuensi visual, suara umpan balik, atau perubahan arena. |
| **60 FPS Top-to-Bottom** | Karakteristik Mesin | Memahami bahwa urutan baris atas diproses lebih dulu daripada baris bawah. |
| **Object Picking** | Mekanisme Otomatis | Menyaring instans objek secara presisi tanpa perlu perulangan manual. |
| **`At the beginning of scene`** | *Other conditions → Scene* | Inisialisasi posisi awal, pengaturan teks pembuka, musik latar, dan penataan kamera. |
| **`Trigger once while true`** | *Other conditions → Advanced* | Mencegah efek suara bertumpuk dan menjaga kalkulasi poin agar tidak berganda. |
| **Sub-events** | Bilah Alat (`Shift + D` / klik kanan) | Membuat pohon keputusan materi berjenjang (misal: Benar vs. Salah). |
| **`For each object`** | Menu Tambah Event (`Shift + W`) | Menerapkan aturan mandiri pada banyak objek soal yang muncul bersamaan. |
| **`Repeat`** | Menu Tambah Event (`Shift + W`) | Mengulang aksi pembuatan/animasi sejumlah `N` kali dalam 1 frame. |
| **Instant Force** | *Movement* (`Add a force`) | Menggerakkan objek secara kontinu (saat tombol ditahan atau *unconditioned event*). |
| **Permanent Force** | *Movement* (`Add a force`) | Meluncurkan proyektil/panah soal secara otonom lewat pemicu sekali jalan. |
| **Event Groups & Comments** | Menu Tambah Event | Mengorganisasi lembar kerja menjadi bab-bab modul yang rapi dan terdokumentasi. |
| **External Events & Link** | *Project Manager* & Menu Event | Berbagi logika terpusat (misal sistem evaluasi pemilahan) ke banyak level adegan. |

---

### Catatan Transparansi Sumber (Bagian A)
* **Eksplisit Berdasarkan Dokumentasi & Tutorial Resmi GDevelop 5**: Struktur anatomi *Events Editor* (kolom *Conditions* di kiri dan *Actions* di kanan), siklus pemrosesan 60 FPS *top-to-bottom*, mekanisme *automatic Object Picking*, operator logika (*AND/Invert/OR*), kondisi `At the beginning of the scene` dan `Trigger once while true`, struktur *Sub-events* dan *Unconditioned events*, perulangan `For each object` dan `Repeat`, perbedaan *Instant Force* (1 frame) vs. *Permanent Force* (berkelanjutan), serta fitur tata kelola *Event Groups*, *Comments*, *External Events*, dan *Link* (beserta pintasan `Shift + A`, `Shift + W`, dan `Shift + D`).
* **Adaptasi & Kontekstualisasi Desain Instruksional**: Analogi kelas (kontrak belajar, bel sekolah, pembagian lembar tugas, perintah olahraga, papan pengumuman lobi), contoh integrasi spesifik panggung *EcoSort* (`ItemSampah`, `TongOrganik`, `EfekBenar`, `TextScore`, `TextLife`), studi kasus lintas mata pelajaran *MathArcher: Panah Pecahan Senilai*, serta panduan 5 kasus *troubleshooting* untuk guru dan perancang pemula.

*(Panduan membaca lanjutan: Bagian B–E di bawah ini mendalami detail operasional masing-masing topik—mulai dari pengendalian kamera/zoom & input lintas perangkat, strategi performa perulangan, sistem koordinat & rotasi objek, hingga modularitas multi-level—sebelum praktik terpadu EcoSort pada Bagian F.)*

---

## Bagian B: Pemicu Adegan (*Scene Triggers*), Pengendalian Kamera, Input Interaksi, dan Deteksi Tabrakan (*Collision*)

*Sumber utama: Dokumentasi resmi **GDevelop 5** (Scene Events, Layers and Cameras, Keyboard, Mouse and Touch, Collision, Distance Conditions) dan prinsip umpan balik konstruktif **Plass, Homer, & Kinzer (2015)**.*

Jika pada **Bagian A** Anda telah memahami cara mesin GDevelop membaca *Event Sheet* (60 FPS *top-to-bottom*, *Object Picking*, dan *Trigger once*), maka pada **Bagian B** ini kita mulai merangkai **indera dan pengendali utama permainan**. Sebuah game edukatif disebut interaktif karena mampu merasakan empat hal sekaligus: (1) kapan sebuah adegan dimulai atau berpindah, (2) area mana yang harus disorot kamera agar materi terbaca jelas, (3) apa yang diketik, diklik, atau disentuh siswa, serta (4) kapan dua objek di panggung saling bersentuhan (*Collision*).

---

### 1. Pemicu Adegan (*Scene Triggers*): Inisialisasi Awal & Transisi Antar-*Scene*

#### 1.1 Konsep Inti & Analogi Pedagogis
Bayangkan urutan kegiatan belajar di sekolah yang terbagi ke dalam beberapa ruang berbeda: ruang lobi (Menu Utama), ruang kelas utama (Arena Bermain), dan ruang refleksi (Layar Evaluasi).
* **`At the beginning of the scene`** ibarat **ritual pembuka kelas**: guru menata papan tulis, menyalakan audio pengantar, dan memastikan suasana siap **satu kali saja** tepat saat kelas dimulai.
* **`Change the scene`** ibarat **mengajak siswa berpindah ruangan**: ketika bel berganti atau siswa menekan tombol "Mulai Belajar", seluruh isi ruang sebelumnya ditutup rapi dan digantikan ruang belajar berikutnya.

#### 1.2 Panduan Langkah di Antarmuka GDevelop 5
**A. Memasang Inisialisasi Adegan (`At the beginning of the scene`):**
1. Buat event baru di baris paling atas *Event Sheet* (`Shift + A`).
2. Klik **Add condition** → tab **Other conditions** → kategori **Scene** → pilih **`At the beginning of the scene`** → klik **OK**.
3. Pada kolom **Actions** di sebelah kanan, susun aksi pembuka secara berurutan (misalnya: menyetel posisi & *zoom* kamera, mengisi teks awal `TextScore`/`TextLife`, menyembunyikan panel umpan balik, dan memutar musik latar dengan opsi *Loop: Yes* serta volume rendah `25–35`).

**B. Memasang Perpindahan Adegan (`Change the scene`):**
1. Buat event baru dengan pemicu klik tombol (misal `BtnMulai` disentuh/diklik) atau tombol keyboard (misal `Enter` dilepas).
2. Klik **Add action** → tab **Other actions** → kategori **Scene** → pilih **`Change the scene`**.
3. Pada parameter **Name of the new scene**, masukkan nama *scene* tujuan di dalam tanda petik dua sesuai ejaan persis di *Project Manager* (misal `"GameplayScene"`).
4. Pada opsi **Stop any other paused scenes**, biarkan **`Yes`** untuk perpindahan normal (Menu → Gameplay → Game Over). Klik **OK**.

```text
VISUALISASI EVENT SHEET (TRANSISI & INISIALISASI ADEGAN):
┌───────────────────────────────────────────┬──────────────────────────────────────────────┐
│ CONDITIONS                                │ ACTIONS                                      │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [Di MenuScene]                            │                                              │
│ The cursor/touch is on BtnMulai           │ Play sound "sfx_klik.wav" (vol: 80)          │
│ Left mouse button was released            │ Change the scene to "GameplayScene"          │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [Di GameplayScene — Baris Paling Atas]    │                                              │
│ At the beginning of the scene             │ Center camera on X: 640, Y: 360 (BaseLayer)  │
│                                           │ Change camera zoom to 1 on layer "BaseLayer" │
│                                           │ Change text of TextScore: set to "Skor: 0"   │
│                                           │ Play music "bgm_taman.mp3" (loop: yes, 30)   │
└───────────────────────────────────────────┴──────────────────────────────────────────────┘
```

> **Catatan Disiplin**: Nama *scene* bersifat peka huruf besar-kecil (*case-sensitive*). Menulis `"gameplayscene"` saat nama aslinya `"GameplayScene"` akan membuat perpindahan adegan gagal dijalankan.

---

### 2. Pengendalian Kamera (*Camera Position*, *Limits*, dan *Camera Zoom*)

#### 2.1 Konsep Inti & Analogi Pedagogis
Pada Modul 2, Anda telah memisahkan **3 lapisan (*layers*)**: `BackgroundLayer`, `BaseLayer`, dan `UILayer`. Di GDevelop 5, **setiap *layer* memiliki kameranya sendiri yang bekerja secara independen**.

Analogi kelasnya: bayangkan `BaseLayer` adalah **meja praktikum besar** yang sedang disorot oleh kamera dokumen (*document camera*) ke layar proyektor, sedangkan `UILayer` adalah **stiker catatan skor dan waktu yang ditempel permanen di bingkai proyektor**. Ketika guru menggeser kamera dokumen atau memperbesar (*zoom in*) lensa ke sebuah preparat mikroskop di meja praktikum, stiker skor di bingkai proyektor **tidak ikut bergeser atau membesar**!

#### 2.2 Empat Aksi Pengendalian Kamera Utama
Semua aksi kamera terletak pada **Add action → Other actions → Layers and cameras**:

1. **`Center the camera on an object`**: Membuat pusat kamera terus mengikuti posisi satu objek (misal karakter maskot penjelajah). Biasanya diletakkan pada *Unconditioned Event* agar kamera bergerak mulus setiap frame.
2. **`Center the camera on an object within limits`** *(Sangat Disarankan untuk Peta Luas)*: Mengikuti objek seperti di atas, namun **dibatasi oleh koordinat tepi kiri, atas, kanan, dan bawah (*Left, Top, Right, Bottom bounds*)**. Ketika karakter mendekati ujung peta, kamera otomatis berhenti menempel di tepi peta sehingga area kosong abu-abu di luar kanvas tidak pernah bocor terlihat oleh siswa.
3. **`Enforce camera boundaries`** *(Alternatif untuk Kamera Manual)*: Jika kamera digeser manual lewat perubahan koordinat `X/Y` (bukan mengikuti karakter), letakkan aksi ini tepat di bawah event gerak kamera untuk memaksa kamera tetap di dalam batas persegi peta.
4. **`Change camera zoom`**: Mengubah skala pembesaran pandangan kamera pada *layer* tertentu:
   * **`1`** = Ukuran normal (`100%`).
   * **`> 1`** (misal `1.4` atau `1.8`) = **Zoom In** (memperbesar objek—ideal untuk menyorot diagram sains, peta wilayah, atau petunjuk kecil).
   * **`< 1`** (misal `0.7` atau `0.5`) = **Zoom Out** (memperluas pandangan—ideal untuk memperlihatkan denah keseluruhan level).

```text
DAMPAK PEMISAHAN LAYER SAAT KAMERA DI-ZOOM (1.4x):
┌────────────────────────────────────────────────────────────────────┐
│ UILayer   (Camera Zoom: TETAP 1.0)                                 │
│  [Skor: 0]           [Petunjuk Singkat]           [Nyawa: 3]       │  ◄─ Utuh & terbaca!
├────────────────────────────────────────────────────────────────────┤
│ BaseLayer (Camera Zoom: 1.4  |  Center on Karakter within limits)  │
│        [ Objek Materi & Area Eksplorasi Tampak 40% Lebih Dekat ]   │  ◄─ Fokus belajar!
└────────────────────────────────────────────────────────────────────┘
```

#### 2.3 Panduan Langkah di Antarmuka GDevelop 5
1. Klik **Add action** → tab **Other actions** → kategori **Layers and cameras**.
2. Pilih **`Change camera zoom`** (atau **`Center the camera on an object within limits`**).
3. Isi parameter utama secara teliti:
   * **Value (untuk Zoom)**: Ketik angka skala, misal `1.4` untuk *zoom in* atau `1` untuk kembali normal.
   * **Left / Top / Right / Bottom (untuk Limits)**: Masukkan batas koordinat piksel peta, misal `Left: 0`, `Top: 0`, `Right: 2560`, `Bottom: 1440`.
   * **Layer**: Ketik `"BaseLayer"` (atau biarkan kosong `""` karena secara baku mengarah ke *Base layer*). **Jangan isi `"UILayer"`!**
   * **Camera number**: Biarkan `0` (kamera bawaan).
4. Klik **OK**.

```text
VISUALISASI EVENT SHEET (PENGENDALIAN KAMERA & ZOOM):
┌───────────────────────────────────────────┬──────────────────────────────────────────────┐
│ CONDITIONS                                │ ACTIONS                                      │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ (No conditions — berjalan tiap frame)     │ Center the camera on Karakter within limits: │
│                                           │   Left: 0, Top: 0, Right: 2560, Bottom: 1440 │
│                                           │   on layer "BaseLayer" (camera: 0)           │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ The cursor/touch is on BtnZoomIn          │ Change camera zoom: set to 1.4               │
│ Left mouse button was released            │   on layer "BaseLayer" (camera: 0)           │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ The cursor/touch is on BtnZoomReset       │ Change camera zoom: set to 1                 │
│ Left mouse button was released            │   on layer "BaseLayer" (camera: 0)           │
└───────────────────────────────────────────┴──────────────────────────────────────────────┘
```

---

### 3. Pemicu Input Pemain: *Keyboard* serta *Mouse & Layar Sentuh*

#### 3.1 Konsep Inti & Analogi Pedagogis
Dalam pembelajaran kelas, siswa dapat mengakses game edukatif lewat **komputer/laptop lab** (papan ketik + tetikus) maupun **tablet/ponsel** (layar sentuh).
* **Input *Keyboard*** ibarat **tombol sakelar meja kontrol**: ada tombol yang bekerja selama terus ditekan (seperti pedal gas) dan ada tombol sekali klik saat dilepas (seperti sakelar lampu).
* **Input *Mouse and Touch*** ibarat **jari siswa yang menunjuk dan mengetuk kartu di atas meja**: kabar baiknya, di GDevelop 5 input sentuhan jari (*touchscreen*) secara bawaan **otomatis dipetakan menyatu dengan klik kiri tetikus (*Left primary mouse button*)**, sehingga satu susunan event yang sama langsung bekerja di laptop maupun Android!

#### 3.2 Memilih Kondisi *Keyboard* yang Tepat
Buka **Add condition → Other conditions → Keyboard**:

| Kondisi *Keyboard* | Kapan Bernilai *True*? | Cocok untuk Aksi Edukatif | Butuh `Trigger once`? |
| :--- | :--- | :--- | :---: |
| **`Key pressed`** | Terus-menerus (60 FPS) **selama tombol ditahan**. | Menggeser keranjang/karakter secara mulus (`Left`, `Right`, `A`, `D`). | **Tidak** (untuk gerak kontinu memakai *Instant Force*). **Ya** (jika untuk aksi sekali jalan). |
| **`Key released`** | Hanya pada **1 frame tepat saat jari melepas tombol**. | Membuka jendela bantuan (`H`), mengganti opsi jawaban, atau menjeda (`P`). | **Tidak perlu** (otomatis hanya 1 frame). |
| **`Any key pressed`** | Saat **sembarang tombol** ditekan. | Layar pembuka *"Tekan tombol apa saja untuk mulai"*. | **Ya** (atau langsung `Change the scene`). |

> **Peringatan Lintas Perangkat (Desktop vs. Android)**: Kondisi di kategori **Keyboard** hanya merespons **papan ketik fisik** dan **tidak memunculkan papan ketik virtual** di ponsel/tablet siswa. Jika target siswa Anda memakai gawai sentuh, selalu sediakan interaksi berbasis **Mouse and touch** (seperti mengetuk objek langsung atau tombol virtual di `UILayer`).

#### 3.3 Memilih Kondisi *Mouse and Touch* yang Tepat
Untuk mencegah objek merespons hanya karena kursor kebetulan melintas di atasnya, selalu pahami pasangan dua kondisi utama berikut:

1. **Pemeriksa Lokasi Kursor/Sentuhan**:
   * Langkah klik: **Add condition → pilih objek (misal `BtnJeda` atau `ItemSampah`) → Mouse and touch → `The cursor/touch is on an object`** → **OK**.
   * Fungsi: Memeriksa apakah ujung kursor/jari berada di dalam area objek **sekaligus melakukan *Object Picking*** pada instans objek tersebut.
2. **Pemeriksa Tekanan Klik/Sentuhan**:
   * **Saat Ditekan/Ditahan**: **Add condition → Other conditions → Mouse and touch → `Mouse button pressed or touch held`** → pilih **`Left (primary)`** → **OK**. (Cocok untuk menahan/menggeser objek atau tombol arah sentuh kontinu; tambahkan `Trigger once while true` jika hanya ingin aksi sekali eksekusi saat awal sentuh).
   * **Saat Dilepas (Klik/Ketuk Selesai)**: **Add condition → Other conditions → Mouse and touch → `Mouse button released`** → pilih **`Left (primary)`** → **OK**. (Paling ideal untuk tombol menu, tombol opsi kuis, dan tombol bantuan karena hanya terpicu **1 kali** tepat saat jari/klik dilepas—mencegah klik tidak sengaja!).

> **Tips Koordinat Lapisan (`CursorX` / `CursorY`)**: Bila Anda memindahkan objek mengikuti posisi jari/kursor secara manual di Modul 3 (sebelum mengenal *Behavior Draggable* pada Modul 4), gunakan ekspresi **`CursorX("BaseLayer", 0)`** dan **`CursorY("BaseLayer", 0)`**. Menyebut nama layer `"BaseLayer"` menjamin koordinat kursor tetap presisi meski kamera sedang bergeser atau di-*zoom*!

```text
VISUALISASI EVENT SHEET (INPUT KEYBOARD & MOUSE/TOUCH LINTAS PERANGKAT):
┌───────────────────────────────────────────┬──────────────────────────────────────────────┐
│ CONDITIONS                                │ ACTIONS                                      │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [Kontrol Keyboard Kontinu — Desktop]      │                                              │
│ Left key is pressed                       │ Add to ItemSampah an instant force of        │
│                                           │   X: -220 px/s, Y: 0 px/s                    │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [Kontrol Klik/Ketuk Sekali — Desktop & HP]│                                              │
│ The cursor/touch is on BtnPetunjuk        │ Show PanelPetunjuk                           │
│ Left mouse button was released            │ Play sound "sfx_klik.wav" (vol: 80)          │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [Tombol Pintas Keyboard Sekali Jalan]     │                                              │
│ H key is released                         │ Show PanelPetunjuk                           │
└───────────────────────────────────────────┴──────────────────────────────────────────────┘
```

---

### 4. Deteksi Tabrakan (*Collision*), *Invert Collision*, & Zona Kedekatan

#### 4.1 Konsep Inti & Analogi Pedagogis
Deteksi tabrakan (**Collision**) bukan hanya untuk game aksi; dalam game edukatif, *Collision* adalah **sensor validasi fisik**. Ibarat siswa memasukkan kepingan gambar ke dalam dua kotak kategori di meja kelas: begitu kepingan menyentuh bibir kotak, guru segera mengetahui pilihan siswa dan memberikan umpan balik langsung (*immediate feedback*).

Di balik layar, kondisi `Collision` memeriksa apakah **Collision Mask (*Hitbox*)** yang telah Anda rapikan pada Modul 2 dari dua objek saling bersentuhan atau bertumpang-tindih (*overlap*).

#### 4.2 Tiga Pola Penggunaan *Collision* & Kedekatan di GDevelop 5
1. **Tabrakan Standar (`Collision`)**:
   * *Langkah klik*: **Add condition → pilih `ObjekA` → Collision → `Collision`** → pilih `ObjekB` → **OK**.
   * *Kegunaan*: Validasi jawaban (`ItemSampah` menyentuh `TongOrganik`) atau deteksi batas arena (`ItemSampah` menyentuh `LantaiTanah`).
2. **Pembalikan Kondisi (`Collision` + *Invert Condition*)**:
   * *Langkah klik*: Sama seperti di atas, lalu aktifkan saklar **Invert condition** (ikon panah merah) sebelum klik **OK**.
   * *Kegunaan*: Mendeteksi saat dua objek **TIDAK sedang bersentuhan**. Contoh krusial: ketika `ItemSampah` menyentuh `TongOrganik`, animasi tong berubah menjadi `"Terbuka"`; begitu sudah **tidak** bertabrakan (`NOT in collision`), animasi tong otomatis kembali ke `"Idle"` (tutup rapat)!
3. **Deteksi Jarak (`Distance between two objects`)**:
   * *Langkah klik*: **Add condition → pilih `Karakter` → Position → `Distance between two objects`** → pilih objek target (misal `PapanFakta`) → masukkan jarak dalam piksel (misal `120`) → **OK**.
   * *Kegunaan*: Memunculkan ikon petunjuk *"Tekan/Ketuk untuk Baca Materi"* saat karakter siswa **mendekat** ke papan informasi atau NPC tanpa harus menabrak badannya secara kaku.

```text
VISUALISASI EVENT SHEET (COLLISION & INVERT COLLISION UNTUK ANIMASI RESPONSIF):
┌───────────────────────────────────────────┬──────────────────────────────────────────────┐
│ CONDITIONS                                │ ACTIONS                                      │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ Change animation of TongOrganik by name      │
│ TongOrganik is true                       │   to "Terbuka"                               │
├───────────────────────────────────────────┼──────────────────────────────────────────────┤
│ [INV] The collision between ItemSampah    │ Change animation of TongOrganik by name      │
│ and TongOrganik is true (TIDAK menabrak)  │   to "Idle"                                  │
└───────────────────────────────────────────┴──────────────────────────────────────────────┘
```

---

### 5. Studi Kasus Penerapan Konkret (Bagian B)

#### 5.1 Penerapan pada Proyek *"EcoSort: Game Pilah Sampah"*
Pada `GameplayScene` (`1280 × 720`, 3 layer: `BackgroundLayer`, `BaseLayer`, `UILayer`), kita menggabungkan pemicu adegan, kendali kamera, input lintas perangkat (*Keyboard* + *Mouse/Touch*), dan *Collision*:

* **Skenario**:
  1. Saat `GameplayScene` dibuka, kamera `BaseLayer` dipusatkan rapi (`X: 640, Y: 360`, *zoom* `1`), teks awal `TextScore`/`TextLife` disiapkan, dan musik latar diputar.
  2. Siswa dapat mengarahkan `ItemSampah` ke kiri/kanan dengan tombol panah *keyboard* (di lab komputer) **atau** mengetuk/menahan area kiri/kanan maupun mengetuk langsung `TongOrganik`/`TongAnorganik` (ramah layar sentuh ponsel; mekanik seret otomatis dengan *Behavior Draggable* akan ditambahkan pada Modul 4).
  3. Saat `ItemSampah` menyentuh `TongOrganik`, tutup tong terbuka dan memicu umpan balik; saat sudah tidak bersentuhan, tutup tong kembali ke `"Idle"`. Jika sampah jatuh menyentuh `LantaiTanah`, suara peringatan berbunyi dan objek dibersihkan disertai pesan *graceful failure* di `TextPetunjuk`.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] INISIALISASI ADEGAN & KAMERA ECOSORT                                            │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ At the beginning of the scene             │ Center camera on X: 640, Y: 360 (BaseLayer)│
│                                           │ Change camera zoom to 1 on "BaseLayer"     │
│                                           │ Change text of TextScore: set to "Skor: 0" │
│                                           │ Change text of TextLife: set to "Nyawa: 3" │
│                                           │ Play music "bgm_taman.mp3" (loop: yes, 30) │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] INPUT PEMAIN (KEYBOARD & TOUCH) + DETEKSI TONG & LANTAI                        │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Left key is pressed                       │ Add to ItemSampah an instant force of      │
│                                           │   X: -220 px/s, Y: 0 px/s                  │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Right key is pressed                      │ Add to ItemSampah an instant force of      │
│                                           │   X: 220 px/s, Y: 0 px/s                   │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The cursor/touch is on BtnJeda            │ Change the scene to "MenuScene"            │
│ Left mouse button was released            │                                            │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ Change animation of TongOrganik to         │
│ TongOrganik is true                       │   "Terbuka"                                │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ [INV] The collision between ItemSampah    │ Change animation of TongOrganik to "Idle"  │
│ and TongOrganik is true                   │                                            │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ Play sound "sfx_jatuh.wav" (vol: 70)       │
│ LantaiTanah is true                       │ Change text of TextPetunjuk to:            │
│ Trigger once while true                   │   "Sampah jatuh ke tanah! Ayo pilah lagi!" │
│                                           │ Delete ItemSampah                          │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

#### 5.2 Penerapan Lintas Mata Pelajaran: *"Jelajah Peta Nusantara"* (IPS / Geografi SMP)
* **Konteks Belajar**: Siswa menggerakkan ikon perahu/penjelajah (`PerahuSiswa`) di atas peta Indonesia berukuran lebar (`2560 × 1440` piksel pada `BaseLayer`) untuk menemukan lokasi persebaran sumber daya alam (`PinKalimantan`, `PinPapua`).
* **Penerapan Konsep Bagian B**:
  1. **Kamera Terbatas**: Kamera `BaseLayer` terus mengikuti `PerahuSiswa` menggunakan `Center the camera on an object within limits` (`0, 0, 2560, 1440`) agar perahu tidak pernah memperlihatkan pinggiran kosong di luar peta.
  2. **Tombol Zoom Kaca Pembesar pada `UILayer`**: Siswa mengklik `BtnKacaPembesar` (memakai `The cursor/touch is on` + `Mouse button released`) untuk mengubah *zoom* kamera `BaseLayer` menjadi `1.5` agar simbol tambang dan legenda peta tampak tajam, sementara tombol kontrol di `UILayer` tetap berukuran normal (`zoom = 1`).
  3. **Sensor Kedekatan & Tabrakan**: Ketika `PerahuSiswa` mendekat dalam jarak `< 100 px` ke `PinKalimantan` (atau bertabrakan dengannya), panel informasi geografi (`PanelFaktaSDA` di `UILayer`) muncul otomatis. *(Catatan jembatan Modul 4: pencatatan progres wilayah yang sudah dikunjungi menggunakan Global Variable serta kuis evaluasi isian teks akan dibangun pada Modul 4.)*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] KAMERA PETA & EKSPLORASI SUMBER DAYA ALAM (GEOGRAFI)                           │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ At the beginning of the scene             │ Hide PanelFaktaSDA                         │
│                                           │ Change camera zoom to 1 on "BaseLayer"     │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ (No conditions)                           │ Center the camera on PerahuSiswa within    │
│                                           │   limits (0, 0, 2560, 1440) on "BaseLayer" │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The cursor/touch is on BtnKacaPembesar    │ Change camera zoom to 1.5 on "BaseLayer"   │
│ Left mouse button was released            │ Play sound "sfx_zoom.wav" (vol: 60)        │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Distance between PerahuSiswa and          │ Show PanelFaktaSDA                         │
│ PinKalimantan is below 100 pixels         │                                            │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ [INV] Distance between PerahuSiswa and    │ Hide PanelFaktaSDA                         │
│ PinKalimantan is below 100 pixels         │                                            │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 6. Panduan Pemecahan Masalah Pemula (*Troubleshooting* Bagian B)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│            5 JEBAKAN KAMERA, INPUT, & COLLISION SERTA SOLUSI CEPATNYA                  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Skor HUD ikut membesar/terpotong    ──► Pastikan Zoom hanya menyasar "BaseLayer"    │
│ 2. Tepi peta muncul ruang kosong abu   ──► Pakai "Center camera ... within limits"     │
│ 3. Game macet di HP (hanya jalan di PC)──► Tambah input "Mouse and touch" / tombol UI  │
│ 4. Tombol aktif saat kursor lewat saja ──► Wajib gabung "Mouse button released" (AND)  │
│ 5. Animasi tong macet "Terbuka" terus  ──► Tambah event [INV] Collision ➔ anim "Idle"  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Kasus 1 — Saat Kamera Di-*Zoom In*, Teks `TextScore` dan `PanelHUD` Ikut Membesar & Keluar Layar**:
   * *Gejala*: Begitu efek sorotan kamera `1.5×` dijalankan, papan skor hilang terpotong di luar pojok layar.
   * *Akar Penyebab*: Objek `TextScore` masih berada di `BaseLayer`, atau parameter *Layer* pada aksi `Change camera zoom` salah diisi `"UILayer"`.
   * *Solusi*: Pindahkan seluruh elemen HUD ke `UILayer`, lalu pastikan parameter *Layer* pada aksi kamera selalu menunjuk `"BaseLayer"` (atau dikosongkan).
2. **Kasus 2 — Ruang Abu-Abu Kosong Terlihat Saat Karakter Mendekati Tepi Peta**:
   * *Gejala*: Di ujung kiri atau bawah arena peta, latar belakang gambar habis dan muncul bidang abu-abu kosong.
   * *Akar Penyebab*: Menggunakan aksi `Center the camera on an object` biasa tanpa batas koordinat peta.
   * *Solusi*: Ganti aksi menjadi **`Center the camera on an object within limits`** dan masukkan batas koordinat sesuai ukuran gambar peta (misal `0, 0, 2560, 1440`).
3. **Kasus 3 — Kontrol Permainan Lancar di Laptop, tetapi Tidak Bisa Dimainkan di Ponsel Siswa**:
   * *Gejala*: Saat dibuka lewat tautan web di Android, siswa mengetuk layar tetapi objek tidak merespons apa pun.
   * *Akar Penyebab*: Seluruh kendali hanya menggunakan kondisi **Keyboard** fisik (`Left/Right key is pressed`) yang tidak tersedia di layar sentuh.
   * *Solusi*: Sediakan alternatif kendali menggunakan kategori **Mouse and touch** (mengetuk objek langsung atau tombol panah visual di `UILayer`).
4. **Kasus 4 — Tombol Menu Langsung Terklik Sendiri Saat Kursor Hanya Melintas**:
   * *Gejala*: Baru menggeser tetikus melewati `BtnMulai`, adegan sudah langsung berpindah tanpa diklik.
   * *Akar Penyebab*: Hanya memasang kondisi `The cursor/touch is on BtnMulai` tanpa memverifikasi tekanan tombol tetikus/sentuhan.
   * *Solusi*: Tambahkan kondisi **`Mouse button released`** (atau `Mouse button pressed or touch held` + `Trigger once`) di dalam blok event yang sama.
5. **Kasus 5 — Animasi `TongOrganik` Terkunci di `"Terbuka"` Selamanya**:
   * *Gejala*: Setelah satu sampah masuk, tutup tong terbuka tetapi tidak pernah menutup kembali.
   * *Akar Penyebab*: Hanya ada event yang mengubah animasi menjadi `"Terbuka"` saat `Collision`, tanpa aturan balik ketika tabrakan berakhir.
   * *Solusi*: Tambahkan event pasangan dengan kondisi `Collision` yang **di-invert (`[INV]`)** untuk mengembalikan animasi `TongOrganik` ke `"Idle"`.

---

### 7. Tabel Ringkasan Cepat Pemicu Adegan, Kamera, Input, & *Collision*

| Fitur / Kondisi / Aksi | Lokasi Menu di GDevelop 5 | Fungsi Utama | Catatan Penting bagi Pemula |
| :--- | :--- | :--- | :--- |
| **`At the beginning of the scene`** | *Other conditions → Scene* | Inisialisasi 1× pada frame pertama (teks, kamera, BGM). | Letakkan di baris paling atas *Event Sheet*. |
| **`Change the scene`** | *Other actions → Scene* | Berpindah layar (`MenuScene` → `GameplayScene`). | Ejaan nama *scene* dalam `"..."` harus persis sama. |
| **`Center camera on object within limits`** | *Other actions → Layers and cameras* | Mengikuti karakter tanpa menembus tepi peta. | Arahkan ke `"BaseLayer"`, jangan ke `"UILayer"`. |
| **`Change camera zoom`** | *Other actions → Layers and cameras* | Sorot detail materi (`> 1`) atau perluas peta (`< 1`). | `1` adalah skala normal; biarkan `UILayer` tetap `1`. |
| **`Key pressed` vs. `Key released`** | *Other conditions → Keyboard* | Gerak kontinu (*pressed*) vs. aksi sekali klik (*released*). | Khusus papan ketik fisik (desktop/laptop). |
| **`The cursor/touch is on` + `Mouse button released`** | *Objek / Other conditions → Mouse and touch* | Deteksi klik/ketuk tombol dan objek lintas desktop & HP. | Wajib digabungkan (AND) agar tidak terpicu saat *hover*. |
| **`Collision` (& `[INV] Collision`)** | *Objek → Collision* | Sensor validasi jawaban, batas lantai, & animasi responsif. | Akurasinya bergantung pada *Custom Collision Mask* (Modul 2). |
| **`Distance between two objects`** | *Objek → Position* | Sensor zona kedekatan (NPC / papan materi / petunjuk). | Ideal untuk memunculkan petunjuk tanpa benturan kaku. |

---

### Catatan Transparansi Sumber (Bagian B)
* **Eksplisit Berdasarkan Dokumentasi Resmi GDevelop 5**: Kondisi `At the beginning of the scene`, aksi `Change the scene` (*Stop any other paused scenes*), aksi kamera pada kategori *Layers and cameras* (`Center the camera on an object`, `Center the camera on an object within limits`, `Enforce camera boundaries`, `Change camera zoom` beserta parameter *Layer* & *Camera number*), pemetaan terpadu *Mouse and touch* (`The cursor/touch is on an object`, `Mouse button pressed or touch held`, `Mouse button released`, ekspresi `CursorX`/`CursorY`), pembedaan *Keyboard* fisik (`Key pressed`, `Key released`, `Any key pressed`) dari perangkat sentuh, serta kondisi `Collision`, *Invert condition*, dan `Distance between two objects`.
* **Adaptasi & Kontekstualisasi Desain Instruksional**: Analogi kelas (ritual pembuka kelas, kamera dokumen vs. stiker skor di proyektor, sakelar meja kontrol vs. kartu meja), skenario terpadu *EcoSort* (`GameplayScene`, `BtnJeda`, `TongOrganik` `"Terbuka"`/`"Idle"`, `LantaiTanah`), studi kasus lintas mata pelajaran *Jelajah Peta Nusantara* (IPS/Geografi SMP), serta 5 kasus *troubleshooting* kamera, input, dan *collision*.

---

## Bagian C: Struktur Alur Bertingkat (*Sub-Events*, *Unconditioned Events*, Logika Percabangan, & Perulangan)

*Sumber utama: Dokumentasi resmi **GDevelop 5** (Sub-events, Standard & Unconditioned Events, Inverted Conditions, While Event, Repeat Event, For Each Object Event) dan prinsip umpan balik konstruktif **Plass, Homer, & Kinzer (2015)**.*

Pada **Bagian A** dan **Bagian B**, Anda telah mempelajari siklus pembacaan 60 frame per detik (60 FPS), mekanisme penyaringan objek (*Object Picking*), serta penanganan pemicu adegan, kamera, input interaksi, dan *Collision*.

Dalam pembuatan game pembelajaran interaktif, tantangan berikutnya adalah menangani **situasi bersyarat yang kompleks dan berulang**. Pembelajaran jarang sekali sesederhana "Jika A maka B". Sering kali logika evaluasi menuntut alur bertingkat:
* *"JIKA siswa melepaskan kartu soal di atas kotak jawaban…"*
  * *"...DAN JIKA kartu tersebut berkategori Organik, MAKA berikan bintang emas."*
  * *"...TETAPI JIKA kartu tersebut BUKAN Organik, MAKA berikan koreksi santun dan kurangi nyawa."*

Struktur logika seperti ini dibangun menggunakan **Unconditioned Events** (untuk proses kontinu), **Sub-Events (Peristiwa Bersarang)**, **Inverted Conditions (Kondisi Terbalik / Negasi)** untuk pola *IF–ELSE*, serta blok perulangan **While**, **Repeat**, dan **For each object**. Bagian C ini membedah cara menyusun pohon keputusan (*decision tree*) dan perulangan *no-code* yang rapi, efisien, dan bebas *bug* di GDevelop 5.

---

### 1. Kejadian Tanpa Kondisi (*Unconditioned Events*)

Sebelum menyusun percabangan bertingkat, pahami dulu batas penggunaan blok event yang **dibiarkan kosong pada sisi *Conditions***. Pada *Unconditioned Event*, aksi di sisi kanan akan **selalu dieksekusi terus-menerus pada setiap frame (60 kali per detik)** selama *scene* aktif.

```text
┌───────────────────────────────────────┬───────────────────────────────────────┐
│ CONDITIONS                            │ ACTIONS                               │
├───────────────────────────────────────┼───────────────────────────────────────┤
│ (Kosong — selalu dieksekusi tiap      │ Add to ItemSampah an instant force    │
│  frame selama scene aktif)            │ of 0 px/s on X and 150 px/s on Y      │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

* **Kapan Tepat Digunakan?**: Menerapkan gerak jatuh/dorongan kontinu dengan ***Instant Force***, menjaga kamera mengikuti karakter (`Center camera`), atau memutar dekorasi animatif secara halus.
* **Kapan Berbahaya Digunakan?**: **Jangan pernah** meletakkan aksi `Play sound`, `Create object`, `Add a permanent force`, atau penambahan skor di dalam *unconditioned event* tanpa syarat, karena akan memicu eksekusi 60× per detik hingga game macet (*crash*) atau melesat tak terkendali.

---

### 2. Konsep & Cara Kerja *Sub-Events* (Logika Bertingkat / Percabangan)

#### 2.1 Konsep Inti & Analogi Pedagogis
Bagi guru, struktur **Sub-Event** identik dengan **Rubrik Penilaian Berjenjang** atau **Kunci Determinasi Tumbuhan**:

> **Aturan Induk (*Parent Event*)**: Periksa apakah siswa mengumpulkan lembar tugas praktikum.  
> ├── **Cabang Anak 1 (*Sub-Event 1*)**: JIKA laporannya lengkap → Beri nilai A.  
> └── **Cabang Anak 2 (*Sub-Event 2*)**: JIKA laporannya kurang tabel data → Beri catatan revisi.

Jika siswa **tidak mengumpulkan tugas** (kondisi induk salah / *False*), guru tidak akan membuang waktu memeriksa isi laporannya (*sub-event* langsung dilewati).

```text
               [ EVENT INDUK (PARENT) ]
          Apakah Kondisi Utama Terpenuhi?
                     │
         ┌───────────┴───────────┐
      BENAR (True)            SALAH (False)
         │                       │
         ▼                       ▼
  [ SUB-EVENT 1 ]          LEWATI SEMUA
  Periksa Syarat A         SUB-EVENT!
         │                 (Hemat Daya CPU)
  [ SUB-EVENT 2 ]
  Periksa Syarat B
```

#### 2.2 Tiga Manfaat Fundamental *Sub-Events*
1. **Pewarisan Seleksi Objek (*Object Picking Inheritance*)**: Jika event induk telah menyaring satu buah apel yang sedang disentuh jari atau menabrak tong di antara lima apel di layar, maka **seluruh *sub-event* di bawahnya otomatis hanya bekerja pada satu buah apel tersebut**. Anda tidak perlu menyaring ulang objek dari awal.
2. **Efisiensi Komputasi (*Optimization*)**: GDevelop membaca lembar kerja 60 kali per detik. Dengan meletakkan pemeriksaan lanjutan di dalam *sub-event*, komputer hanya mengecek kondisi anak saat kondisi induk benar-benar aktif—menjaga game tetap ringan di gawai sekolah berspesifikasi rendah.
3. **Menghindari Duplikasi Syarat**: Anda tidak perlu menuliskan ulang kondisi induk (misal `Collision ItemSampah with TongOrganik`) pada setiap cabang evaluasi benar maupun salah.

#### 2.3 Panduan Langkah di Antarmuka GDevelop 5
1. Buat event induk terlebih dahulu (klik tombol **Add a new event** atau tekan `Shift + A`).
2. Masukkan kondisi induk pada kolom kiri (misal deteksi pelepasan sentuhan atau tabrakan).
3. Klik pada baris event induk tersebut hingga muncul garis tepi biru penanda aktif.
4. Pada bilah alat atas, klik ikon **Add a sub-event to the selected event** (atau klik kanan event induk → **Add sub-event**; pintasan bawaan `Shift + D`).
5. Baris baru akan muncul menjorok ke dalam (*indented*) dengan garis penghubung vertikal di bawah baris induk.

#### 2.4 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [PARENT] EVENT INDUK: CEK TABRAKAN FISIK                                               │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ // Induk mendeteksi kontak fisik           │
│ TongOrganik is true                       │ (Kosongkan aksi jika hanya sebagai filter) │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [SUB-EVENT 1: PILIHAN TEPAT]        │ │   │                                      │ │
│   │ The animation of ItemSampah is      │ │   │ Play sound "sound_benar.wav"         │ │
│   │ "Apel"                              │ │   │ Delete ItemSampah                    │ │
│   ├─────────────────────────────────────┤ │   ├──────────────────────────────────────┤ │
│   │ [SUB-EVENT 2: PILIHAN KELIRU]       │ │   │                                      │ │
│   │ The animation of ItemSampah is      │ │   │ Play sound "sound_salah.wav"         │ │
│   │ "BotolPlastik"                      │ │   │ Change text of TextPetunjuk to       │ │
│   │                                     │ │   │   "Coba lagi ke Tong Biru ya!"       │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

*(Catatan pengayaan: Efek tambahan seperti getar layar / camera shake dapat dipasang melalui ekstensi resmi pada Modul 4.)*

---

### 3. Kondisi Terbalik (*Inverted Conditions / NOT Operator*) & Pola *IF–ELSE*

#### 3.1 Konsep Inti & Analogi Pedagogis
Dalam logika biner komputer, memeriksa ketiadaan suatu hal (*NOT*) sering kali lebih ringkas daripada mendaftar puluhan kemungkinan yang ada.
* *Analogi*: Daripada guru membuat aturan: *"JIKA siswa bernama Ali, ATAU Budi, ATAU Citra, ATAU Deni (sampai 30 anak)…*, guru cukup berkata: *"JIKA siswa **BUKAN** ketua kelas, silakan duduk."*

Di GDevelop 5, hampir semua kondisi memiliki sakelar **Invert condition (NOT)**. Ketika sakelar ini diaktifkan, kondisi yang tadinya mencari nilai *True* akan berbalik mencari nilai *False*.

```text
   Kondisi Normal  : "Apakah kursor menyentuh Tombol?" ──► [ YA ] ──► Jalankan Aksi
   Kondisi Terbalik: "Kursor TIDAK menyentuh Tombol"   ──► [ YA ] ──► Jalankan Aksi
```

#### 3.2 Panduan Langkah Mengaktifkan *Inverted Condition*
1. Klik **Add condition** pada baris peristiwa.
2. Pilih objek dan nama kondisi yang diinginkan (misalnya: `ItemSampah` → **Collision** → `TongOrganik`).
3. Gulir ke bagian paling bawah jendela konfigurasi kondisi tersebut.
4. Temukan sakelar **Invert condition** (ditandai ikon tanda seru/panah merah).
5. Geser sakelar ke posisi **ON** (aktif), lalu klik **OK**.
* *Ciri Visual*: Pada *Events Editor*, kondisi terbalik ditandai ikon penanda negasi berwarna merah di samping teks kondisi.

#### 3.3 Membangun Struktur *IF–ELSE* Menggunakan *Inverted Condition*
GDevelop tidak menyediakan blok bernama `"ELSE"` secara eksplisit. Logika **"JIKA… MAKA… JIKA TIDAK…"** dibangun secara elegan menggunakan pasangan kondisi normal dan kondisi terbalik di dalam *sub-event*:

```text
VISUALISASI POLA IF-ELSE:
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [PARENT] KETIKA SENTUHAN / KLIK JAWABAN DILEPAS                                        │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Touch or left mouse button was released   │ (Event induk menyaring momen lepas jari)   │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [SUB-EVENT: BLOK IF (BENAR)]        │ │   │                                      │ │
│   │ Collision ItemSampah with           │ │   │ Change animation of TongOrganik      │ │
│   │ TongOrganik is true                 │ │   │   to "Terbuka"                       │ │
│   ├─────────────────────────────────────┤ │   ├──────────────────────────────────────┤ │
│   │ [SUB-EVENT: BLOK ELSE (TIDAK KENA)] │ │   │                                      │ │
│   │ [INV] Collision ItemSampah with     │ │   │ Put ItemSampah at X: 640, Y: 80      │ │
│   │ TongOrganik (INVERTED)              │ │   │   (kembalikan ke posisi awal)        │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 4. Pohon Keputusan Edukatif Berlapis (*Multi-Branch Decision Tree*)

Ketika membangun sistem evaluasi interaktif yang utuh, kita menggabungkan event induk, *sub-event* tingkat 1, dan *sub-event* tingkat 2 untuk membentuk **Pohon Keputusan Edukatif Berlapis**:

```text
                         [ TAHAP 1: INPUT PEMAIN ]
                      Siswa melepaskan jari dari layar
                                     │
                                     ▼
                      [ TAHAP 2: VALIDASI AREA ]
                 Apakah Sampah berada di atas Tong?
                                     │
                  ┌──────────────────┴──────────────────┐
               YA (True)                             TIDAK (False)
                  │                                     │
                  ▼                                     ▼
       [ TAHAP 3: KOGNISI MATERI ]               Kembalikan Sampah
   Apakah Jenis Sampah == Jenis Tong?            ke Posisi Awal (Batal)
                  │
         ┌────────┴────────┐
      COCOK              KELIRU
         │                  │
         ▼                  ▼
    Umpan Balik        Umpan Balik
   Bintang Emas      Koreksi Santun
```

#### 4.1 Penempatan Kritis `Trigger once while true` pada Alur Bersarang
Aturan emas penempatan pemicu tunggal pada pohon bertingkat:
* **Letakkan `Trigger once while true` pada level *sub-event* terbawah tempat aksi suara, efek visual, atau pengubahan skor berada**, BUKAN di event induk paling atas (kecuali jika induknya memang pemicu tunggal seperti `Mouse button released`).
* Jika Anda menaruh `Trigger once` di induk teratas yang mendeteksi tabrakan berkelanjutan, maka ketika tabrakan terjadi, induk hanya dievaluasi sekali pada frame pertama dan menolak mengevaluasi ulang cabang *sub-event* lain apabila status objek berubah di frame berikutnya.

---

### 5. Blok Perulangan Khusus: `For each object`, `Repeat`, dan `While`

Klik tombol **`+` / panah kecil** (*Add another type of event*, pintasan `Shift + W`) di samping tombol *Add event* pada bilah alat atas untuk mengakses tiga blok perulangan utama berikut:

#### 5.1 Struktur `For each object` Bersarang (*Nested Instance Loop*)
* **Cara Kerja**: Mengambil satu objek (atau *Object Group*), lalu mengulang eksekusi seluruh kondisi dan aksi di dalamnya **satu kali untuk setiap instans** secara individual.
* **Kapan Wajib Dipakai?**: Ketika memeriksa relasi banyak-ke-banyak (*many-to-many*), misalnya ada **5 butir `ItemSampah`** jatuh bersamaan dan **2 butir menyentuh `TongOrganik` pada frame yang persis sama**. Tanpa `For each object`, pembuatan `EfekBenar` di `ItemSampah.X(), ItemSampah.Y()` bisa hanya terjadi sekali atau memakai koordinat satu instans saja.
* **Tips Performa**: Letakkan `For each object` sebagai ***sub-event*** di bawah kondisi penyaring (misal di bawah `Collision ItemSampah with TongOrganik`) agar GDevelop hanya mengiterasi instans yang benar-benar bertabrakan, bukan ratusan objek pasif di seluruh arena.

#### 5.2 Struktur `Repeat` (Pengulangan Terukur Sejumlah *N* Kali per *Frame*)
* **Cara Kerja**: Menjalankan blok aksi/sub-event di dalamnya sebanyak angka bulat **`N` kali berturut-turut dalam 1 frame yang sama** sebelum melanjutkan ke event berikutnya.
* **Kegunaan Edukatif**: Di bawah `At the beginning of the scene`, gunakan `Repeat 4 times` untuk memunculkan 4 kotak opsi jawaban atau 5 bintang indikator secara otomatis.
* **Peringatan**: Jangan pernah memasang `Repeat` pada *unconditioned event* tanpa pengaman (`At the beginning of the scene` atau `Trigger once`), karena `Repeat 10 times` di 60 FPS berarti mengeksekusi aksi **600 kali setiap detik**!

#### 5.3 Struktur `While` (Pengulangan Selama Syarat Masih Benar)
* **Konsep Inti**: Peristiwa **While** mengulang eksekusi aksinya berkali-kali secara instan di dalam **satu frame yang sama** selama kondisinya masih bernilai benar (*True*).
* **Bahaya Ekstrem — Perulangan Tanpa Henti (*Infinite Loop / Freeze*)**: Jika kondisi pada `While` tidak pernah menjadi salah (*False*) akibat aksi di dalamnya, game akan **mogok total (*hang/freeze*)** karena komputer terjebak selamanya di satu baris tersebut dan tidak pernah sempat menggambar frame berikutnya!
* **Aturan Wajib**: Di dalam kolom aksi blok `While`, **harus selalu ada instruksi yang mengubah angka penghitung atau kondisi penguji** sehingga perulangan pasti berhenti dalam beberapa putaran.
* **Rekomendasi bagi Pemula**: Hindari `While` untuk pergerakan visual biasa; prioritaskan `Repeat` atau *Sub-event* biasa, dan gunakan `While` hanya bila jumlah putaran benar-benar dinamis (misalnya mengacak posisi objek hingga tidak saling menumpuk saat inisialisasi).

---

### 6. Studi Kasus Penerapan Terpadu (Bagian C)

#### 6.1 Proyek Utama: *"EcoSort: Game Pilah Sampah"*
Membangun pohon keputusan 3 tingkat saat siswa melepaskan `ItemSampah` di atas `TongOrganik`, lengkap dengan umpan balik *positive reinforcement* dan *graceful failure*:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] EVALUASI PEMILAHAN SAMPAH BERTINGKAT                                           │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // TINGKAT 1: SIKLUS INPUT SENTUHAN       │                                            │
│ Touch or left mouse button was released   │ (Jari siswa diangkat dari layar)           │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [TINGKAT 2: VALIDASI AREA TONG]     │ │   │                                      │ │
│   │ The collision between ItemSampah    │ │   │ (Sampah mengenai area bibir tong)    │ │
│   │ and TongOrganik is true             │ │   │                                      │ │
│   │                                     │ │   │                                      │ │
│   │   ┌───────────────────────────────┐ │ │   │   ┌────────────────────────────────┐ │ │
│   │   │ [TINGKAT 3A: MATERI SESUAI]   │ │ │   │   │ Show EfekBenar                 │ │ │
│   │   │ Animation of ItemSampah is    │ │ │   │   │ Put EfekBenar at ItemSampah.X()│ │ │
│   │   │ "Apel"                        │ │ │   │   │               Y: ItemSampah.Y()│ │ │
│   │   │ Trigger once while true       │ │ │   │   │ Delete ItemSampah              │ │ │
│   │   ├───────────────────────────────┤ │ │   │   ├────────────────────────────────┤ │ │
│   │   │ [TINGKAT 3B: MISKONSEPSI]     │ │ │   │   │ Change text of TextPetunjuk: = │ │ │
│   │   │ Animation of ItemSampah is    │ │ │   │   │ "[color=#D32F2F]Ingat! Botol   │ │ │
│   │   │ "BotolPlastik"                │ │ │   │   │ plastik itu Anorganik![/color]"│ │ │
│   │   │ Trigger once while true       │ │ │   │   │ Put ItemSampah at X: 640, Y: 80│ │ │
│   │   └───────────────────────────────┘ │ │   │   └────────────────────────────────┘ │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

**Penjelasan Alur 3 Tingkat:**
1. **Tingkat 1**: Komputer hanya bekerja saat siswa mengangkat jari / melepas klik (`was released`).
2. **Tingkat 2**: Komputer menyaring (*Object Picking*) hanya instans `ItemSampah` yang menyentuh `TongOrganik`; sampah lain diabaikan.
3. **Tingkat 3A**: Jika animasinya `"Apel"` (Organik), munculkan efek `EfekBenar` tepat di koordinat sampah lalu hapus instans tersebut.
4. **Tingkat 3B**: Jika animasinya `"BotolPlastik"` (Anorganik ditaruh ke tong Organik), tampilkan umpan balik korektif BBCode pada `TextPetunjuk` di `UILayer`, lalu kembalikan sampah ke bagian atas panggung agar siswa belajar memperbaiki pilihannya (*graceful failure*).

---

#### 6.2 Contoh Lintas Mata Pelajaran: IPA / Biologi — *"JaringMakanan: Klasifikasi Herbivora & Karnivora"*
* **Kebutuhan**: Siswa memberi makan hewan di kebun binatang virtual.
* **Objek**: `HewanUji`, `ItemPakan` (Animasi: `"Daging"`, `"Rumput"`), `TxtUmpanBalik`.
* **Logika**: Deteksi tabrakan antara `ItemPakan` dan `HewanUji`, lalu cabangkan evaluasi berdasarkan jenis hewan dan pola *IF–ELSE* (`Inverted Condition`) untuk jenis pakan:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] EVALUASI ADAPTASI MAKANAN HEWAN (BIOLOGI)                                      │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemPakan and       │ (Pakan menyentuh mulut hewan)              │
│ HewanUji is true                          │                                            │
│                                           │                                            │
│   ┌─────────────────────────────────────┐ │   ┌──────────────────────────────────────┐ │
│   │ [SUB-EVENT 1: HEWAN RUMINANSIA]     │ │   │                                      │ │
│   │ The animation of HewanUji is "Sapi" │ │   │ (Evaluasi makanan khusus sapi)       │ │
│   │                                     │ │   │                                      │ │
│   │   ┌───────────────────────────────┐ │ │   │   ┌────────────────────────────────┐ │ │
│   │   │ Pakan Cocok (Herbivora)       │ │ │   │   │ Change text of TxtUmpanBalik: =│ │ │
│   │   │ Animation of ItemPakan is     │ │ │   │   │ "Tepat! Sapi adalah Herbivora."│ │ │
│   │   │ "Rumput"                      │ │ │   │   │ Delete ItemPakan               │ │ │
│   │   ├───────────────────────────────┤ │ │   │   ├────────────────────────────────┤ │ │
│   │   │ Pakan Keliru (NOT Rumput)     │ │ │   │   │ Change text of TxtUmpanBalik: =│ │ │
│   │   │ [INV] Animation of ItemPakan  │ │ │   │   │ "Keliru! Sapi adalah pemakan   │ │ │
│   │   │ is "Rumput" (INVERTED)        │ │ │   │   │ tumbuhan, bukan daging."       │ │ │
│   │   └───────────────────────────────┘ │ │   │   └────────────────────────────────┘ │ │
│   └─────────────────────────────────────┘ │   └──────────────────────────────────────┘ │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 7. Panduan Pemecahan Masalah (*Troubleshooting* Bagian C)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│             5 GEJALA GALAT ALUR BERTINGKAT & CARA MENGATASINYA                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Game Berhenti Total (Mogok/Freeze)  ──► Ada perulangan "While" tanpa kondisi henti  │
│ 2. Cabang Anak Tidak Pernah Dieksekusi ──► Kondisi Induk ternyata bernilai False       │
│ 3. Suara Meledak 60x di Cabang Anak    ──► Letakkan "Trigger once" di dalam Sub-Event  │
│ 4. Salah Objek Terhapus saat Inverted  ──► Isolasi instans aktif di Induk lebih dulu   │
│ 5. Teks Feedback Benar/Salah Berkedip  ──► Jadikan cabang saling eksklusif (IF-ELSE)   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Kasus 1 — Game Tiba-Tiba Membeku Total (*White Screen / Freeze*) Saat Tombol Ditekan**:
   * *Gejala*: Jendela *Preview* macet total dan CPU komputer bekerja keras.
   * *Akar Penyebab*: Blok **`While`** di mana aksi di kolom kanan tidak pernah mengubah kondisi penguji sehingga terjadi *infinite loop* di frame yang sama.
   * *Solusi*: Tutup *Preview*, pastikan aksi dalam `While` pasti membuat kondisinya menjadi *False* setelah beberapa putaran, atau ganti dengan blok **`Repeat`** yang jumlah putarannya terbatas jelas.
2. **Kasus 2 — *Sub-Event* Sudah Rinci tetapi Sama Sekali Tidak Berjalan**:
   * *Gejala*: Animasi selebrasi pada *sub-event* tingkat 3 tidak pernah tampil walau jawaban benar.
   * *Akar Penyebab*: Salah satu kondisi pada **Event Induk (Tingkat 1 atau 2)** tidak terpenuhi (*False*), sehingga komputer melewati seluruh cabang di bawahnya.
   * *Solusi*: Uji keterpicuan induk terlebih dahulu (misalnya pasang aksi sementara memutar bunyi klik atau mengubah teks indikator di event induk).
3. **Kasus 3 — Suara Jawaban Benar Berbunyi Nyaring Tanpa Henti di Cabang Anak**:
   * *Gejala*: Efek suara tepuk tangan mengulang puluhan kali saat sampah masih menyentuh tong.
   * *Akar Penyebab*: `Trigger once while true` lupa dipasang pada *sub-event* tingkat terbawah atau keliru diletakkan hanya di induk.
   * *Solusi*: Pasang `Trigger once while true` pada baris terbawah kondisi di dalam *sub-event* yang memutar suara/efek.
4. **Kasus 4 — Kondisi Terbalik (*Inverted*) Menghapus Objek yang Salah**:
   * *Gejala*: Guru ingin mengembalikan/menghapus satu sampah yang salah sasaran, tetapi seluruh sampah lain di panggung ikut terdampak.
   * *Akar Penyebab*: Kondisi `[INV] Collision ItemSampah with TongOrganik` memilih **seluruh** instans `ItemSampah` di panggung yang sedang tidak menyentuh tong.
   * *Solusi*: Batasi *Object Picking* dengan menyaring instans spesifik di event induk terlebih dahulu sebelum menerapkan kondisi terbalik di *sub-event*.
5. **Kasus 5 — Logika Benar & Salah Berjalan Simultan (Teks Umpan Balik Berkedip)**:
   * *Gejala*: Saat salah memilah, teks `"Benar"` sempat berkedip sepersekian detik sebelum berganti `"Salah"`.
   * *Akar Penyebab*: Cabang benar dan salah tidak saling meniadakan (*mutually exclusive*), atau aksi di cabang atas mengubah status objek sehingga cabang bawah ikut bernilai *True* pada frame yang sama.
   * *Solusi*: Gunakan pasangan kondisi tegas yang saling meniadakan (pola *IF–ELSE* dengan *Inverted condition* atau pengecekan nama animasi yang berbeda tegas).

---

### 8. Tabel Ringkasan Komparasi Struktur Alur GDevelop 5

| Struktur Logika | Simbol / Pintasan | Sifat Alur Eksekusi | Kapan Wajib Digunakan dalam Game Edukasi? |
| :--- | :---: | :--- | :--- |
| **Standard Event** | `Shift + A` | Datar / Sejajar (*Top-to-Bottom* biasa) | Aturan mandiri sederhana (misal: tombol jeda ditekan). |
| **Unconditioned Event** | *(Kolom kondisi kosong)* | Berjalan kontinu tiap frame (60 FPS) | Gerak konstan *Instant Force* & kamera mengikuti karakter. |
| **Sub-Event** | Ikon Sub-event / `Shift + D` | Menjorok (Hierarkis / Bergantung Induk) | Evaluasi materi bertingkat, menu cabang, pewarisan *Object Picking*. |
| **Inverted Condition** | Sakelar **Invert** (Ikon Merah) | Negasi (Mencari kondisi TIDAK / BUKAN) | Membangun pola *IF–ELSE* dan mendeteksi jawaban keliru. |
| **`For each object`** | Menu Tambah Event (`Shift + W`) | Mengulang per instans satu per satu | Memproses banyak objek soal/sampah secara independen bersamaan. |
| **`Repeat` (*N* times)** | Menu Tambah Event (`Shift + W`) | Berulang tepat `N` kali dalam 1 frame | Mengotomatisasi pembuatan beberapa objek/kartu saat inisialisasi. |
| **`While` Event** | Menu Tambah Event (`Shift + W`) | Berulang di frame sama hingga *False* | Penataan dinamis saat inisialisasi (*wajib punya kondisi berhenti!*). |
| **`Trigger once while true`** | *Other conditions → Advanced* | Membatasi aksi tepat 1 kali eksekusi | Ditempatkan di *sub-event* terbawah pemutar SFX & efek umpan balik. |

---

### Catatan Transparansi Sumber (Bagian C)
* **Eksplisit Berdasarkan Dokumentasi Resmi GDevelop 5**: Struktur *Unconditioned Events*, mekanisme pembuatan *Sub-events* (ikon bilah alat / klik kanan / `Shift + D`) dan pewarisan *Object Picking* (*Object Picking Inheritance*), fitur sakelar **Invert condition** (*NOT*), cara kerja perulangan **`For each object`**, **`Repeat`**, dan **`While`** (melalui menu tambah tipe event `Shift + W`), serta perilaku `Trigger once while true` di dalam rantai event bersarang.
* **Adaptasi & Kontekstualisasi Desain Instruksional**: Analogi rubrik penilaian berjenjang dan kunci determinasi materi ajar, rancangan pohon keputusan 3 tingkat pada proyek *EcoSort* (`Input Sentuh → Validasi Area Tong → Validasi Kognisi Organik/Anorganik`), studi kasus kurikulum IPA/Biologi adaptasi makanan hewan ruminansia (*JaringMakanan*), serta panduan 5 kasus *troubleshooting* khusus mitigasi *infinite loop* dan galat logika negasi bagi pendidik pemula.

---

## Bagian D: Sistem Gerak, Vektor Gaya (*Forces*), dan Dinamika Rotasi

*Sumber utama: Dokumentasi resmi **GDevelop 5** (Base Object Actions: Forces, Move Toward Position/Object, Stop the Object, Angles & Rotation, Edit Points) dan prinsip kinematika visual game edukatif.*

Pada bagian sebelumnya, Anda telah menguasai anatomi peristiwa (*Events Editor*), siklus pembacaan 60 FPS, seleksi objek (*Object Picking*), manipulasi kamera multi-lapisan, input lintas perangkat, serta percabangan alur bertingkat (*Sub-events*).

Sekarang, kita melangkah ke aspek yang membuat game benar-benar terasa hidup: **menggerakkan dan memutar objek**. Dalam konteks pedagogis, gerakan dalam game edukatif bukan sekadar dekorasi visual, melainkan **media penyampaian konsep ilmiah dan tantangan kinestetik**:
* Menyimulasikan gerak jatuh vertikal saat sampah meluncur ke bawah (*EcoSort*).
* Menjelaskan arah vektor dan gerak melingkar dalam pelajaran IPA Fisika.
* Mengatur perputaran sudut jarum jam atau busur derajat dalam pelajaran Matematika Geometri.

Di GDevelop 5, seluruh pergerakan dasar ini dapat dirancang murni menggunakan **Event Sheet** bawaan melalui sistem vektor gaya (*Forces*) dan manipulasi transformasi sudut tanpa memerlukan baris kode teks.

---

### 1. Vektor Gaya: *Instant Force* vs. *Permanent Force*

#### 1.1 Konsep Inti & Analogi Pedagogis
Untuk menggerakkan objek di ruang 2D, GDevelop menerapkan konsep fisika vektor melalui perintah **Add a force**. Namun, pemula sering kali terjebak karena mesin membedakan gaya menjadi dua sifat yang bertolak belakang:

* ***Instant Force* (Gaya Sesaat)**:
  * *Analogi Pedagogis*: Seperti **mendorong gerobak pasir atau mengayuh sepeda**. Selama kaki Anda terus mengayuh (kondisi tombol ditekan terus atau *Unconditioned Event*), sepeda akan melaju stabil. Begitu kayuhan dihentikan, gaya pendorong langsung hilang dan gerak berhenti.
  * *Cara Kerja Teknis*: Gaya ini **hanya berlaku selama 1 frame (1/60 detik)**. Pada frame berikutnya, mesin otomatis menghapus gaya tersebut. Oleh karena itu, *Instant Force* harus dipicu berulang-ulang setiap frame (diletakkan pada *Unconditioned Event* atau kondisi input yang sedang ditahan).
* ***Permanent Force* (Gaya Permanen/Konstan)**:
  * *Analogi Pedagogis*: Seperti **melepaskan anak panah dari busur atau meluncurkan kembang api**. Anda cukup menarik tali busur dan melepaskannya **satu kali saja**. Setelah terlepas, anak panah akan terus terbang membelah udara secara mandiri tanpa perlu didorong lagi.
  * *Cara Kerja Teknis*: Gaya ini disimpan di memori objek dan **terus bekerja tanpa henti di setiap frame** sampai ada perintah pembatalan (`Stop the object`). Cukup dipanggil **satu kali saja** (misalnya pada `At the beginning of the scene`, saat objek baru diciptakan, atau bersama `Trigger once while true`).

```text
                 SIKLUS KERJA VEKTOR GAYA GDEVELOP

  [ INSTANT FORCE ]                      [ PERMANENT FORCE ]
  Dipicu pada Frame 1                    Dipicu pada Frame 1
  ┌───────────────────────┐              ┌───────────────────────┐
  │ Benda Melaju          │              │ Benda Melaju          │
  └───────────────────────┘              └───────────────────────┘
             │                                      │
  Frame 2 (1/60 dtk kemudian):           Frame 2 s.d. Seterusnya:
  ┌───────────────────────┐              ┌───────────────────────┐
  │ Gaya PADAM OTOMATIS!  │              │ Gaya TETAP BEKERJA!   │
  │ Benda langsung diam.  │              │ Benda terus melesat.  │
  └───────────────────────┘              └───────────────────────┘
  (Wajib dipicu tiap frame)              (Cukup dipicu 1x saja)
```

#### 1.2 Dua Metode Penentuan Arah Gaya
GDevelop menyediakan dua cara matematis untuk menentukan arah luncuran (satuan kecepatan otomatis menyesuaikan *delta time* dalam **piksel per detik / `px/s`**):
1. **Polar / Sudut & Kecepatan (`Add a force (angle)`)**:
   * Menentukan arah menggunakan besaran sudut derajat (`0°–360°`) dan kecepatan (`px/s`).
   * Sangat praktis untuk proyektil, tembakan, gerak searah hadap objek (`Objek.Angle()`), atau gerak jatuh vertikal lurus ke bawah (`90°`).
2. **Kartesius / Komponen Sumbu X & Y (`Add a force`)**:
   * Menentukan kecepatan terpisah pada sumbu horizontal (`X`) dan sumbu vertikal (`Y`).
   * Contoh: `X = 0`, `Y = 150` px/detik berarti objek jatuh tegak lurus ke bawah. Jika `X = 120`, `Y = 120`, objek meluncur miring diagonal ke kanan bawah.

#### 1.3 Menghentikan Gaya Permanen (*Stop the Object*)
Karena *Permanent Force* membuat objek melesat selamanya, Anda membutuhkan mekanisme pengereman:
* **Aksi `Stop the object`**: Menghapus seluruh akumulasi gaya permanen yang menempel pada objek seketika, sehingga kecepatannya langsung kembali menjadi `0` px/detik.
* **Catatan Damping / Perlambatan**: Pada pengaturan gaya bertahap (*damping* di aksi gerak tertentu atau pengurangan kecepatan manual), nilai peredaman mengatur seberapa cepat laju melambat; untuk kontrol pemula paling stabil, padukan `Permanent Force` + `Stop the object` atau gunakan `Instant Force` pada kondisi kontinu.

#### 1.4 Panduan Langkah di Antarmuka GDevelop 5

**A. Memberi Gaya Jatuh Permanen pada Objek (Dipicu 1× di Awal Adegan):**
1. Buka tab **GameplayScene (Events)** → klik **Add a new event** (`Shift + A`).
2. Kolom *Conditions*: Klik **Add condition** → **Other conditions → Scene** → **`At the beginning of the scene`** → **OK**.
3. Kolom *Actions*: Klik **Add action** → pilih objek **`ItemSampah`** → kategori **Movement / Forces** → pilih **`Add a force (angle)`**.
   * **Angle (in degrees)**: Ketik `90` (arah bawah).
   * **Speed (in pixels per second)**: Ketik `120`.
   * Pilih mode gaya: **Permanent**.
4. Klik **OK**.

**B. Menggerakkan Objek dengan Gaya Instan (Kontrol *Keyboard* Kontinu):**
1. Buat event baru (`Shift + A`).
2. Kolom *Conditions*: **Other conditions → Keyboard → `Key pressed`** → pilih tombol `Left`.
3. Kolom *Actions*: Pilih **`TongOrganik`** (atau **`ItemSampah`**) → **`Add a force (angle)`** → Angle: `180` (kiri), Speed: `250`, pilih mode **Instant** → **OK**.

#### 1.5 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] SISTEM GAYA KINEMATIKA DASAR                                                   │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Luncuran Permanen: Dipanggil 1x Saja   │                                            │
│ At the beginning of the scene             │ Add to ItemSampah a permanent force,       │
│                                           │ angle: 90 degrees, speed: 120 px/s         │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Gerak Instan: Dipicu Selama Ditekan    │                                            │
│ Key "Right" is pressed                    │ Add to TongOrganik an instant force,       │
│                                           │ angle: 0 degrees, speed: 250 px/s          │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Pengereman Total Saat Benturan         │                                            │
│ The collision between ItemSampah and      │ Stop the object ItemSampah                 │
│ LantaiTanah is true                       │                                            │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 2. Menggerakkan Objek Menuju Target (*Add a Force to Move Toward*)

#### 2.1 Konsep Inti & Analogi Pedagogis
Dalam pembelajaran interaktif, sering kali kita ingin sebuah objek meluncur lurus menuju target tertentu tanpa harus pusing menghitung rumus trigonometri sinus dan kosinus secara manual.
* *Analogi Pedagogis*: Seperti **serbuk besi yang tertarik ke kutub batang magnet**, atau **lebah yang terbang lurus menuju bunga**. Objek secara otomatis menghitung lintasan garis lurus terpendek menuju target.

GDevelop menyediakan dua aksi terpadu di kategori **Movement / Forces**:
1. **`Add a force to move toward a position`**: Menggerakkan objek menuju titik koordinat statis `(X, Y)`. Sangat cocok untuk mengembalikan kartu soal ke posisi rak semula saat siswa membatalkan pilihan.
2. **`Add a force to move toward an object`**: Menggerakkan objek menuju instans objek lain yang posisinya dapat terus berpindah-pindah (dinamis).

```text
         [ ItemSampah ] (Posisi Sembarang)
               \
                \   Lintasan Vektor Terpendek
                 \  (Dihitung Otomatis oleh Mesin)
                  ▼
          ┌──────────────┐
          │ TongOrganik  │ (Target Dinamis di Panggung)
          └──────────────┘
```

> **Tips Anti-Gemetar (*Anti-Jitter*)**: Saat memindahkan objek menuju posisi titik (misal `CursorX("BaseLayer", 0)`), selalu tambahkan syarat jarak minimal (misal `Distance > 5 pixels`) atau gunakan mode **`Instant`** agar objek berhenti rapi setibanya di titik tujuan dan tidak bergetar bolak-balik. *(Untuk gerak menghindari rintangan/labirin, GDevelop menyediakan Behavior **Pathfinding** yang akan dibahas pada Modul 4.)*

#### 2.2 Panduan Langkah di Antarmuka GDevelop 5
1. Buat event baru atau *sub-event* evaluasi.
2. Kolom *Conditions*: Klik **Add condition** → pilih **`ItemSampah`** → **Position → `Distance between two objects`** → Target: `TongOrganik`, Operator: `< (less than)`, Value: `120` → **OK**.
3. Kolom *Actions*:
   * Tambahkan **`Stop the object ItemSampah`** (untuk mematikan gaya jatuh permanen sebelumnya).
   * Klik **Add action** → pilih **`ItemSampah`** → **Movement / Forces → `Add a force to move toward an object`**.
   * **Target object**: Pilih **`TongOrganik`**, **Speed**: ketik `350`, pilih mode **Instant** (karena kondisi jarak aktif terus setiap frame).
4. Klik **OK**.

#### 2.3 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] EFEK TARIKAN MAGNETIK TONG SAMPAH                                              │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Distance between ItemSampah and           │ Stop the object ItemSampah                 │
│ TongOrganik is < 120 pixels               │ Add to ItemSampah an instant force to move │
│                                           │ toward TongOrganik at speed: 350 px/s      │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 3. Dinamika Sudut & Mekanika Rotasi (*Angle Convention & Rotation*)

#### 3.1 Konvensi Sistem Sudut GDevelop 5
Pendidik dengan latar belakang sains dan matematika murni wajib memperhatikan perbedaan mendasar koordinat layar komputer:

> **PERINGATAN GEOMETRI LAYAR**:  
> Pada bidang Kartesius matematika sekolah, sumbu `Y` positif mengarah ke **ATAS**, sehingga sudut `90°` menunjuk ke arah vertikal atas.  
> Namun pada layar monitor komputer dan GDevelop, titik `(0, 0)` berada di **pojok kiri atas kanvas**, dan sumbu **`Y` positif mengarah ke BAWAH**. Akibatnya, arah putaran sudut positif bergerak **searah jarum jam (*clockwise*)**.

```text
                           SISTEM SUDUT GDEVELOP 5
                                    270° (ATAS / -Y)
                                        ▲
                                        │
       180° (KIRI / -X) ◄───────────────┼───────────────► 0° / 360° (KANAN / +X)
                                        │
                                        ▼
                                    90° (BAWAH / +Y)
```

* **`0°` (atau `360°`)**: Menghadap horizontal lurus ke **KANAN** (`+X`).
* **`90°`**: Menghadap vertikal lurus ke **BAWAH** (`+Y`).
* **`180°`**: Menghadap horizontal lurus ke **KIRI** (`-X`).
* **`270°`**: Menghadap vertikal lurus ke **ATAS** (`-Y`).

#### 3.2 Tiga Aksi Kunci Manipulasi Sudut & Rotasi

| Nama Aksi GDevelop 5 | Fungsi & Karakteristik |
| :--- | :--- |
| **`Change the angle`** | Mengubah orientasi sudut secara instan/langsung tanpa transisi (misal langsung set ke `0°` atau `180°`). |
| **`Rotate`** | Memutar objek secara terus-menerus dengan kecepatan angular tertentu dalam derajat per detik (`deg/second`; positif = searah jarum jam, negatif = berlawanan arah jarum jam). |
| **`Rotate toward position` / `Rotate toward angle`** | Memutar moncong objek secara halus menghadap koordinat target atau sudut tertentu dengan batas kecepatan sudut (`angular speed`). |

#### 3.3 Peran Kritis Titik Poros (*Center Point*)
Mengapa objek Anda berputar secara aneh saat aksi rotasi dipanggil?
* **Poros Rotasi Berada di Titik `Center`**: Setiap objek *Sprite* memiliki titik geometris internal. Aksi rotasi GDevelop **selalu berputar mengelilingi titik `Center`**.
* **Jebakan Titik Sudut**: Jika posisi titik `Center` bergeser atau tertinggal di dekat pojok kiri atas `(0, 0)`, objek tidak berputar di tempatnya sendiri, melainkan **berayun melingkar lebar seperti baling-baling kincir**.
* *Langkah Perbaikan*: Buka *Sprite Editor* → klik **Edit points** → pastikan titik `Center` berada tepat di tengah visual gambar (atau aktifkan pusat otomatis), lalu centang *Share same points for all animations*.

```text
   [ Titik Center Presisi di Tengah ]         [ Titik Poros Rusak (di Sudut Kiri) ]
             ┌─────────┐                                 + ┌─────────┐
             │    +    │                                   │         │
             └─────────┘                                   └─────────┘
      (Berputar Halus di Tempat)                     (Berayun Melingkar Lebar)
```

#### 3.4 Panduan Langkah di Antarmuka GDevelop 5

**A. Membuat Objek Berputar Halus Terus-Menerus:**
1. Buat *Unconditioned Event* (tanpa kondisi).
2. Kolom *Actions*: Klik **Add action** → pilih objek **`ItemSampah`** → kategori **Angle / Direction** → pilih **`Rotate`**.
3. **Angular speed (in degrees per second)**: Ketik `45` (searah jarum jam) → klik **OK**.

**B. Mengarahkan Moncong Objek Menghadap Kursor/Sentuhan:**
1. Kolom *Conditions*: **Other conditions → Mouse and touch → `Mouse button pressed or touch held`** (`Left (primary)`).
2. Kolom *Actions*: Pilih **`AnakPanah`** → **`Rotate toward position`**:
   * **X position**: Ketik `CursorX("BaseLayer", 0)` *(disarankan untuk kompatibilitas desktop & layar sentuh; `MouseX("BaseLayer")` adalah nama lama yang setara)*.
   * **Y position**: Ketik `CursorY("BaseLayer", 0)`.
   * **Angular speed**: Ketik `300` deg/s → klik **OK**.

#### 3.5 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] SISTEM ROTASI & SUDUT PANDANG                                                  │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Animasi Rotasi Melayang di Udara       │                                            │
│ (No conditions)                           │ Rotate ItemSampah at 45 deg/second         │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Menoleh Menghadap Target Kursor/Sentuh │                                            │
│ Mouse button pressed or touch held (Left) │ Rotate AnakPanah toward position:          │
│                                           │ X: CursorX("BaseLayer", 0),                │
│                                           │ Y: CursorY("BaseLayer", 0)                 │
│                                           │ at angular speed: 300 deg/second           │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

> **Catatan Batas Modul 3 → Modul 4 (*Built-in Forces* vs. *Physics 2.0 Behavior*):**  
> Gaya dorong (*instant/permanent force*) yang kita pelajari pada Modul 3 adalah **sistem gerak bawaan (*built-in forces*)** yang ringan dan ideal untuk game pemilahan, kuis tangkap objek, maupun *top-down*. Apabila pada Modul 4 Anda memasang **Physics 2.0 Behavior** pada sebuah objek untuk simulasi gravitasi/pantulan realistis, **jangan mencampur** *built-in forces* dengan *Physics 2.0* pada objek yang sama—gunakan aksi gaya khusus milik *Physics 2.0*.

---

### 4. Studi Kasus Penerapan Terpadu (Bagian D)

#### 4.1 Proyek Utama: *"EcoSort: Game Pilah Sampah"*
Membangun perilaku kinematika sampah secara komprehensif:
1. Saat adegan dimulai, sampah meluncur jatuh secara alami menggunakan gaya permanen (`Angle: 90°`, `Speed: 100 px/s`). *(Alternatif setara pada Bagian F: menggunakan Instant Force di event tanpa kondisi agar mudah dijeda sewaktu-waktu.)*
2. Selama melayang di udara, sampah berotasi santai (`40 deg/s`) agar terasa dinamis.
3. Ketika sampah berada dalam radius hisap `TongOrganik` (`< 120 px`), hentikan gaya jatuh dengan `Stop the object`, lalu tarik sampah masuk ke mulut tong menggunakan `Add a force to move toward an object` (*Instant*) sembari memiringkannya menghadap tong.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] KINEMATIKA SAMPAH: JATUH, ROTASI, & SEDOTAN TONG                               │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // 1. Inisialisasi Luncuran Jatuh         │                                            │
│ At the beginning of the scene             │ Add to ItemSampah a permanent force,       │
│                                           │ angle: 90 degrees, speed: 100 px/s         │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // 2. Efek Daun/Sampah Goyang Melayang    │                                            │
│ (No conditions)                           │ Rotate ItemSampah at 40 deg/second         │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // 3. Gaya Tarik Magnetik Mulut Tong      │                                            │
│ Distance between ItemSampah and           │ Stop the object ItemSampah                 │
│ TongOrganik is < 120 pixels               │ Add to ItemSampah an instant force to move │
│                                           │ toward TongOrganik at speed: 400 px/s      │
│                                           │ Rotate ItemSampah toward position:         │
│                                           │ X: TongOrganik.X(), Y: TongOrganik.Y()     │
│                                           │ at angular speed: 250 deg/second           │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

#### 4.2 Contoh Lintas Mata Pelajaran: IPA Fisika / Astronomi — *"AstroOrbit: Simulasi Gravitasi Tata Surya"*
* **Tujuan Pembelajaran**: Siswa memahami bagaimana interaksi antara **kecepatan maju linier** dan **pembelokan arah menuju pusat (sentripetal)** membentuk lintasan orbit planet melingkari matahari.
* **Objek**: `Matahari` (posisi statis di tengah layar: `640, 360`), `SatelitBumi`.
* **Prinsip Mekanika**: Satelit diberi dorongan maju searah sudut hadapnya sendiri (`SatelitBumi.Angle()`) menggunakan *Instant Force*, sementara pada saat bersamaan sudutnya dibelokkan perlahan menuju koordinat `Matahari` menggunakan `Rotate toward position`.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [GROUP] SIMULASI HUKUM ORBIT PLANET (IPA FISIKA / ASTRONOMI)                           │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ (No conditions)                           │ // Maju searah moncong sudut sendiri       │
│                                           │ Add to SatelitBumi an instant force,       │
│                                           │ angle: SatelitBumi.Angle(), speed: 220 px/s│
│                                           │                                            │
│                                           │ // Belokkan sudut memusat ke Matahari      │
│                                           │ Rotate SatelitBumi toward position:        │
│                                           │ X: Matahari.X(), Y: Matahari.Y()           │
│                                           │ at angular speed: 70 deg/second            │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

*Hasil Pembelajaran*: Planet melaju membentuk lintasan orbit kurva yang stabil dan harmonis tanpa memerlukan pemrograman kalkulus diferensial yang rumit.

---

### 5. Panduan Pemecahan Masalah (*Troubleshooting* Bagian D)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│              5 GEJALA BUG MEKANIKA GERAK & CARA MENGATASINYA                           │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Objek Melesat Cepat Seperti Roket    ──► Menggunakan Permanent Force di tiap frame  │
│ 2. Objek Hanya Bergeser 1 Piksel        ──► Menggunakan Instant Force + Trigger Once   │
│ 3. Objek Berputar Mengayun Melebar      ──► Titik poros "Center" tidak tepat di tengah │
│ 4. Arah Gerak Terbalik (90° vs 270°)    ──► Ingat: 90° = BAWAH, 270° = ATAS di GDevelop│
│ 5. Objek Menembus Lantai Begitu Saja    ──► Lupa aksi "Stop the object" saat Collision │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Kasus 1 — Objek Meluncur Semakin Lama Semakin Cepat Hingga Hilang dari Layar (*Runaway Acceleration*)**:
   * *Gejala*: Sampah tiba-tiba melesat luar biasa cepat dalam hitungan detik keluar kanvas.
   * *Akar Penyebab*: Aksi **`Permanent Force`** dipasang pada baris tanpa syarat (*Unconditioned Event*) atau tombol ditahan, sehingga setiap 1/60 detik mesin menumpuk gaya baru (*stacking forces*).
   * *Solusi*: Pindahkan *Permanent Force* ke event sekali jalan (`At the beginning of the scene` atau tambah `Trigger once while true`), atau ubah modenya menjadi **`Instant Force`** bila memang dipicu tiap frame.
2. **Kasus 2 — Tombol Ditekan, Objek Hanya Bergerak 1 Piksel lalu Berhenti Kaku**:
   * *Gejala*: Siswa menekan panah kanan, karakter maju sangat tipis sekali lalu diam meski tombol masih ditahan.
   * *Akar Penyebab*: Menggunakan **`Instant Force`** bersamaan dengan `Trigger once while true`. Gaya instan padam otomatis setelah 1/60 detik.
   * *Solusi*: Hapus `Trigger once while true` agar `Key pressed` terus mendorong dengan *Instant Force* selama tombol ditahan, atau ganti menjadi *Permanent Force* jika ingin objek meluncur mandiri.
3. **Kasus 3 — Objek Berputar Mengayun Seperti Baling-Baling Rusak**:
   * *Gejala*: Saat aksi rotasi dipanggil, objek berputar melingkar lebar mengelilingi ruang kosong.
   * *Akar Penyebab*: Titik `Center` pada editor *Sprite* tidak berada di tengah simetris gambar (bergeser ke sudut).
   * *Solusi*: Buka *Sprite Editor* → **Edit points** → pusatkan titik `Center` tepat di tengah gambar (atau gunakan *automatic center*).
4. **Kasus 4 — Arah Gerak Vertikal Terbalik (`90°` vs. `270°`)**:
   * *Gejala*: Berniat meluncurkan balon/roket naik ke **ATAS** dengan sudut `90°` (mengikuti trigonometri buku matematika), objek justru meluncur turun ke **BAWAH**—atau sebaliknya memberi `270°` untuk jatuh malah melesat ke atas.
   * *Akar Penyebab*: Sumbu `+Y` pada GDevelop mengarah ke **bawah**, sehingga konvensi sudut searah jarum jam: **`90° = BAWAH`** dan **`270° = ATAS`**.
   * *Solusi*: Gunakan patokan `0° = Kanan`, `90° = Bawah`, `180° = Kiri`, dan `270° = Atas`.
5. **Kasus 5 — Objek Menembus Dinding atau Lantai Meski Deteksi Tabrakan Sudah Aktif**:
   * *Gejala*: `ItemSampah` menyentuh `LantaiTanah`, tetapi terus meluncur tembus keluar panggung.
   * *Akar Penyebab*: Gaya permanen yang menempel pada objek belum dihentikan meskipun tabrakan terdeteksi.
   * *Solusi*: Tambahkan aksi **`Stop the object ItemSampah`** (atau `Delete ItemSampah` bila memang harus dibersihkan) pada blok kondisi `Collision` dengan `LantaiTanah`.

---

### 6. Tabel Ringkasan Komparasi Sistem Gerak GDevelop 5

| Perintah Mekanika | Kategori Menu | Sifat & Durasi Daya | Rekomendasi Penggunaan Edukatif |
| :--- | :--- | :--- | :--- |
| **`Add a force` (X/Y atau Angle — Instant)** | *Movement / Forces* | 1 Frame (Padam otomatis) | Kontrol manual pemain via tombol keyboard/sentuh, atau gerak jatuh kontinu yang mudah dijeda. |
| **`Add a force` (X/Y atau Angle — Permanent)** | *Movement / Forces* | Konstan (Aktif hingga dihentikan) | Peluncuran proyektil kuis, anak panah, atau gerak jatuh otonom (dipicu 1× saja). |
| **`Stop the object`** | *Movement / Forces* | Menetralkan seluruh gaya permanen | Mengerem objek saat menabrak lantai, dinding, atau mencapai garis finis. |
| **`Add a force to move toward a position`** | *Movement / Forces* | Menuju koordinat `(X, Y)` otomatis | Mengembalikan kartu soal ke posisi rak awal saat siswa membatalkan pilihan. |
| **`Add a force to move toward an object`** | *Movement / Forces* | Mengejar instans target dinamis | Tarikan magnetik mulut tong sampah, objek koleksi mendekati maskot siswa. |
| **`Change the angle`** | *Angle / Direction* | Instan (Tanpa transisi) | Mengubah arah hadap karakter seketika (misal `0°` kanan / `180°` kiri). |
| **`Rotate`** | *Angle / Direction* | Berputar kontinu (`deg/second`) | Kincir angin animasi, sampah berputar santai saat jatuh di udara. |
| **`Rotate toward position`** | *Angle / Direction* | Menoleh bertahap (`angular speed`) | Mengarahkan moncong panah ke `CursorX`/`CursorY` atau orbit planet ke matahari. |

---

### Catatan Transparansi Sumber (Bagian D)
* **Eksplisit Berdasarkan Dokumentasi Resmi GDevelop 5**: Mekanisme dan siklus kerja sistem gaya vektor bawaan (*Instant Force* 1 frame vs. *Permanent Force* berkelanjutan), sistem koordinat & konvensi sudut 2D searah jarum jam (`0°` kanan, `90°` bawah, `180°` kiri, `270°` atas), aksi `Stop the object`, aksi `Add a force to move toward a position / an object` beserta rekomendasi ekspresi `CursorX("BaseLayer", 0)` / `CursorY("BaseLayer", 0)` untuk kompatibilitas desktop dan layar sentuh, ketergantungan poros rotasi pada titik `Center` di *Edit points*, serta pemisahan *built-in forces* dari *Physics 2.0 Behavior*.
* **Adaptasi & Kontekstualisasi Desain Instruksional**: Analogi pedagogis (gerobak dorong/sepeda vs. anak panah busur; serbuk besi magnet), integrasi kinematika *EcoSort* (jatuh vertikal, rotasi melayang, dan efek tarikan magnetik mulut tong), studi kasus lintas mata pelajaran IPA Fisika/Astronomi (*AstroOrbit*), serta panduan 5 kasus *troubleshooting* kinematika bagi guru pemula.

---

## Bagian E: Manajemen dan Modularitas Logika (*Event Groups*, *Comments*, *External Events*, & *Link*)

*Sumber utama: Dokumentasi resmi **GDevelop 5** (Event Groups, Comments, External Events & Link Events) dan prinsip rekayasa perangkat lunak modular (Don't Repeat Yourself / DRY).*

Pada **Bagian A hingga D**, Anda telah berhasil merakit berbagai potongan logika: mulai dari pembacaan alur 60 FPS, seleksi objek (*Object Picking*), manipulasi kamera dan transisi adegan, percabangan bertingkat (*Sub-events*), hingga vektor gaya gerak (*Forces*) dan rotasi.

Namun, seiring bertambahnya fitur interaktif, muncul sebuah tantangan besar yang sering dihadapi guru dan pemula: **Lembar Peristiwa yang Membengkak (*Spaghetti Events*)**. Bayangkan jika game edukasi Anda memiliki 150 baris peristiwa yang bercampur tanpa label—di mana logika tombol jeda bercampur dengan rumus jatuhnya sampah—lalu Anda harus membuat 5 level permainan yang berbeda. Jika terjadi kesalahan aturan di Level 1, apakah Anda rela memperbaikinya secara manual satu per satu di Level 2, 3, 4, dan 5?

Di sinilah peran penting **Manajemen & Modularitas Logika**. GDevelop 5 menyediakan tiga fitur arsitektur visual untuk merapikan, mendokumentasikan, dan memodularisasi lembar peristiwa:
1. ***Event Groups* (Grup Peristiwa)**: Mengorganisasi dan mengelompokkan blok logika ke dalam folder tematik yang dapat diciutkan atau dinonaktifkan sementara.
2. ***Comments* (Catatan Pengembang)**: Mendokumentasikan rasional pedagogis di balik angka dan aturan game.
3. ***External Events* & *Link* (Peristiwa Eksternal & Tautan)**: Menerapkan prinsip *Don't Repeat Yourself (DRY)* dengan membuat satu lembar logika terpusat yang dapat dipakai bersama di berbagai adegan (*scenes*).

---

### 1. *Event Groups* (Grup Peristiwa): Strukturasi Modul Visual

#### 1.1 Konsep Inti & Analogi Pedagogis
Bagi seorang pendidik, lembar kerja *Event Sheet* tanpa grup diibaratkan seperti **tumpukan kertas ujian siswa dari tiga kelas berbeda yang tercecer di satu meja tanpa map pembatas**. Guru akan kesulitan mencari berkas tertentu dan rentan salah menilai.

> ***Event Group*** berfungsi sebagai **Buku Catatan Bersekat atau Map Arsip Berwarna**. Fitur ini membungkus sejumlah baris peristiwa yang memiliki tujuan fungsional serupa ke dalam satu wadah berlabel tebal.

```text
       LEMBAR KERJA BERANTAKAN                LEMBAR KERJA MODULAR (GROUPS)
  ┌────────────────────────────────┐     ┌────────────────────────────────────┐
  │ Event 1: Gerak Sampah          │     │ ▼ [GROUP] KINEMATIKA & GRAVITASI   │
  │ Event 2: Klik Tombol Jeda      │ ──► │   ├── Event 1: Gerak Sampah        │
  │ Event 3: Deteksi Tabrakan Tong │     │   └── Event 4: Efek Melayang       │
  │ Event 4: Efek Melayang         │     ├────────────────────────────────────┤
  │ Event 5: Cek Skor & UI         │     │ ▼ [GROUP] ANTARMUKA & NAVIGASI (UI)│
  └────────────────────────────────┘     │   └── Event 2: Klik Tombol Jeda    │
                                         └────────────────────────────────────┘
```

#### Mengapa *Event Group* Sangat Krusial?
1. **Dapat Diciutkan (*Fold / Collapse*)**: Klik panah kecil di samping nama grup untuk menyembunyikan puluhan baris logika yang sudah selesai dan teruji, sehingga fokus Anda tetap terjaga pada bagian yang sedang dikerjakan.
2. **Kode Warna Visual**: Anda dapat mengganti warna latar setiap grup (misal biru untuk inisialisasi, hijau untuk gerak, oranye untuk evaluasi) agar struktur *Event Sheet* langsung terbaca sekilas.
3. **Aktivasi/Deaktivasi Seketika untuk Pengujian (*Toggle Disable*)**: Klik kanan pada judul grup → **Toggle disabled** untuk mematikan sementara seluruh isi grup saat mencari sumber *bug* tanpa perlu menghapus satu pun baris logika di dalamnya.
4. **Performa Mesin Tetap Terjaga**: Komputer tetap membaca baris demi baris di dalam grup dari atas ke bawah (60 FPS) tanpa menambah beban komputasi.

#### 1.2 Panduan Langkah di Antarmuka GDevelop 5
1. Buka tab **GameplayScene (Events)**.
2. Pada bilah alat (*toolbar*) atas *Events Editor*, klik tombol **`+` / panah kecil** (*Add another type of event*, pintasan `Shift + W`) di samping tombol *Add event*.
3. Pilih opsi **Event group** dari menu *drop-down*.
4. Kotak grup baru akan muncul di lembar kerja dengan teks baku `Group`.
5. Klik teks tersebut, lalu ketikkan nama tema yang jelas, misalnya: `[SISTEM] MEKANIKA GRAVITASI & JATUH SAMPAH`.
6. **Memasukkan Baris ke Dalam Grup**:
   * Klik dan tahan bilah pegangan di sebelah kiri baris event yang ingin dimasukkan.
   * Seret (*drag*) baris tersebut ke arah bawah judul grup hingga garis pemandu biru bergeser sedikit **menjorok ke dalam (*indented*)**, lalu lepaskan.

#### 1.3 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ▼ [GROUP] 01 - INISIALISASI PANGGUNG DAN STATUS AWAL                                   │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ At the beginning of the scene             │ Hide EfekBenar                             │
│                                           │ Change the text of TextPetunjuk: =         │
│                                           │ "Pilah sampah sesuai jenisnya!"            │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ▼ [GROUP] 02 - NAVIGASI UI & KONTROL SISTEM                                            │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The cursor/touch is on BtnJeda            │ Pause and start a new scene                │
│ Left mouse button was released            │ "PauseMenuScene"                           │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 2. *Comments* (Catatan Kaki): Dokumentasi Pedagogis & Kolaborasi

#### 2.1 Konsep Inti & Analogi Pedagogis
Bagi guru, **Comment** diibaratkan seperti **catatan kecil pada *sticky note* (Post-It) yang ditempelkan pada RPP (Rencana Pelaksanaan Pembelajaran)**.

> Catatan ini **sama sekali tidak dibaca atau dieksekusi oleh mesin komputer** (`0%` beban komputasi). Warna latar dan hurufnya dapat disesuaikan (misal kuning cerah atau abu-abu lembut) dan sepenuhnya ditujukan untuk pembaca manusia: guru perancang, rekan sejawat, atau diri Anda sendiri enam bulan ke depan.

```text
   ┌──────────────────────────────────────────────────────────────────────┐
   │ CATATAN PEDAGOGIS (COMMENT):                                         │
   │ Kecepatan jatuh sengaja disetel 100 px/detik agar anak usia 7-9 tahun│
   │ memiliki rentang waktu observasi 4 detik sebelum sampah menyentuh    │
   │ tanah, mendukung penalaran diferensiasi kognitif.                    │
   └──────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
           (Komputer mengabaikan kotak ini saat game dijalankan!)
```

#### Kapan Pendidik Wajib Menggunakan *Comments*?
1. **Mendokumentasikan Rasional Nilai Angka (*Balancing*)**: Menjelaskan alasan pemilihan angka tertentu (durasi respons, kecepatan jatuh, atau batas toleransi jarak sentuh).
2. **Penanda Tugas Belum Selesai (*TODO Marker*)**: Menandai bagian yang menunggu revisi (misal: `// TODO Modul 4: ganti aturan seret manual dengan Behavior Draggable & tambah skor dinamis`).
3. **Panduan Kolaborasi Guru Lain (*OER*)**: Jika game edukasi dibagikan kepada sesama guru di MGMP/KKG, kotak komentar memandu rekan guru mengubah soal atau teks umpan balik tanpa merusak alur program.

*(Catatan teknis: Blok **Comment** dan **Link** tidak dapat menampung sub-event di dalamnya.)*

#### 2.2 Panduan Langkah di Antarmuka GDevelop 5
1. Di bilah alat atas *Events Editor*, klik tombol **`+` / panah kecil** (`Shift + W`) → pilih **Comment**.
2. Kotak catatan akan disisipkan ke lembar peristiwa.
3. Klik dua kali teks di dalam kotak untuk menulis penjelasan edukatif Anda, lalu klik di luar kotak untuk menyimpan (klik kanan bila ingin mengubah warna latar/teks komentar).
4. Seret kotak komentar ke posisi tepat di atas baris event yang dijelaskan.

#### 2.3 Visualisasi Blok *Event Sheet*

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ // CATATAN INSTRUKTUR:                                                                 │
│ // Blok di bawah ini menggunakan toleransi jarak sentuh 120 px untuk mengimbangi       │
│ // akurasi motorik halus siswa SD yang bermain di tablet layar sentuh.                 │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ Distance between ItemSampah and           │ Add to ItemSampah an instant force to move │
│ TongOrganik is < 120 pixels               │ toward TongOrganik at speed: 350 px/s      │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 3. *External Events* & *Link*: Arsitektur Logika Terpusat (*Reusable Logic*)

#### 3.1 Konsep Inti & Analogi Pedagogis
Bayangkan sebuah sekolah dengan 6 ruang kelas berbeda (`Kelas 1A`, `1B`, `2A`, dst.) yang semuanya memiliki **Tata Tertib Sekolah** yang sama persis:
* *Pendekatan Konvensional yang Keliru (Copy-Paste)*: Guru mencetak dan menempel poster tata tertib di 6 ruang kelas satu per satu. Saat satu aturan direvisi, guru harus berkeliling mengganti 6 poster secara manual.
* *Pendekatan Modular Modern (**External Events** & **Link**)*: Tata tertib dipasang di **Papan Pengumuman Utama Sekolah (*External Events*)**. Di setiap pintu kelas, cukup dipasang papan petunjuk (*Link*): *"Seluruh murid di kelas ini mematuhi aturan di Papan Utama."* Jika tata tertib diubah, **cukup ubah 1 dokumen induk**, dan seluruh kelas otomatis terbarukan!

```text
                                [ EXTERNAL EVENT ]
                        "LogikaGlobalPilahSampah"
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
            [ Link di Level 1 ] [ Link di Level 2 ] [ Link di Level 3 ]
            GameplayScene       LevelKantin         LevelPantai
            (Taman Kota)        (Kantin Sekolah)    (Tepi Pantai)
```

#### Keuntungan Mutlak *External Events* bagi Game Edukasi:
1. **Konsistensi Evaluasi Belajar**: Mekanisme verifikasi jawaban benar/salah berjalan identik di semua tingkatan materi.
2. **Efisiensi Waktu Pengembang**: Menghilangkan pekerjaan *copy-paste* puluhan baris event saat menambah level baru.
3. **Minim Risiko Galat**: Mencegah kelalaian umum saat menyalin manual (misalnya lupa memperbarui satu kondisi di Level 3).

#### 3.2 Peran Krusial *Associated Scene* & Konsistensi Nama Objek
Saat Anda membuat berkas *External Events*, lembar ini berdiri sendiri tanpa panggung visual. Lalu bagaimana GDevelop tahu objek apa saja yang tersedia?

> ***Associated Scene*** adalah adegan yang dipilih untuk **meminjamkan daftar objeknya** ke dalam lembar *External Events* saat Anda menyusun kondisi dan aksi.

Jika Anda memilih `GameplayScene` sebagai *Associated Scene*, maka `ItemSampah`, `TongOrganik`, `EfekBenar`, dan `UILayer` langsung muncul di kotak pencarian editor. **Syarat penting saat dipakai di level lain**: pastikan nama objek di `LevelKantin` dan `LevelPantai` **sama persis** (atau jadikan objek tersebut sebagai *Global Object* melalui menu titik tiga di *Objects Panel* → *Set as global object*).

#### 3.3 Panduan Langkah Praktis di Antarmuka GDevelop 5

**A. Membuat Berkas *External Events*:**
1. Buka **Project Manager** (pojok kiri atas) → perluas bagian **External events** → klik **Add external events** (`+`).
2. Klik titik tiga pada berkas baru → **Rename** → beri nama deskriptif tanpa spasi: **`LogikaGlobalPilahSampah`**.
3. Klik dua kali `LogikaGlobalPilahSampah` untuk membukanya.
4. Pada bilah atas (*Choose the associated scene*), pilih **`GameplayScene`**.
5. Susun blok logika terpusat (lengkap dengan *Event Groups* dan *Comments*) di lembar ini.

**B. Menautkan (*Link*) ke Dalam Adegan Permainan:**
1. Kembali ke tab **GameplayScene (Events)** (maupun `LevelKantin` / `LevelPantai`).
2. Klik tombol **`+` / panah kecil** (`Shift + W`) → pilih **Link**.
3. Klik kotak teks pada baris tautan, lalu ketik/pilih **`LogikaGlobalPilahSampah`**.
4. Seret baris `Link` ke urutan *top-to-bottom* yang tepat (misalnya di bawah grup inisialisasi level), karena saat dijalankan GDevelop menyisipkan seluruh isi *External Events* tepat di titik letak baris `Link` tersebut.

#### 3.4 Visualisasi Blok *Event Sheet*

```text
VISUALISASI DI DALAM GameplayScene (Events):
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ▼ [GROUP] PANGGUNG LEVEL 1 & INISIALISASI KHUSUS                                       │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ At the beginning of the scene             │ Change the text of TextPetunjuk: =         │
│                                           │ "Level 1: Lingkungan Taman Bermain"        │
└───────────────────────────────────────────┴────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [LINK] TAUTAN KE LOGIKA GLOBAL EVALUASI                                                │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Include external events named LogikaGlobalPilahSampah                                  │
└────────────────────────────────────────────────────────────────────────────────────────┘

VISUALISASI DI DALAM LogikaGlobalPilahSampah (External Events):
┌───────────────────────────────────────────┬────────────────────────────────────────────┐
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ // Logika Terpusat Pemilahan Sampah       │                                            │
│ The collision between ItemSampah and      │ Show EfekBenar                             │
│ TongOrganik is true                       │ Put EfekBenar at TongOrganik.X(),          │
│ Animation of ItemSampah is "Apel"         │                   TongOrganik.Y()          │
│ Trigger once while true                   │ Delete ItemSampah                          │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 4. Studi Kasus Penerapan Terpadu (Bagian E)

#### 4.1 Proyek Utama: *"EcoSort: Game Pilah Sampah"* (Skala Multi-Level)
Membangun arsitektur proyek modular untuk *EcoSort* yang disiapkan berkembang menjadi 3 panggung level berbeda:
* Adegan 1: `GameplayScene` (Taman Kota — Level 1).
* Adegan 2: `LevelKantin` (Kantin Sekolah — Level 2).
* Adegan 3: `LevelPantai` (Tepi Laut — Level 3).

Seluruh logika bersama (evaluasi tabrakan sampah, efek partikel, dan tombol jeda `BtnJeda`) dipusatkan ke **`LogikaGlobalPilahSampah`**, sedangkan tiap *scene* cukup memuat inisialisasi unik levelnya + satu baris **`Link`**:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ // REPOSITORY LOGIKA TERPUSAT ECOSORT: LogikaGlobalPilahSampah                          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ ▼ [GROUP] 01 - EVALUASI PEMILAHAN SAMPAH KATEGORI ORGANIK                              │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between ItemSampah and      │ Show EfekBenar                             │
│ TongOrganik is true                       │ Put EfekBenar at TongOrganik.X(),          │
│ Animation of ItemSampah is "Apel"         │                   TongOrganik.Y()          │
│ Trigger once while true                   │ Delete ItemSampah                          │
├───────────────────────────────────────────┴────────────────────────────────────────────┤
│ ▼ [GROUP] 02 - NAVIGASI UI JEDA PENDIDIK                                               │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The cursor/touch is on BtnJeda            │ Pause and start a new scene                │
│ Left mouse button was released            │ "PauseMenuScene"                           │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

#### 4.2 Contoh Lintas Mata Pelajaran: Bahasa Indonesia — *"AksaraNusa: Menjodohkan Antonim & Sinonim"*
* **Konteks**: Game literasi membaca untuk SD/SMP dengan 5 bab kosakata (Bab 1: Hewan, Bab 2: Kata Sifat, Bab 3: Lingkungan, dst.).
* **Kebutuhan**: Setiap bab memiliki kartu kosakata berbeda, tetapi **aturan evaluasi penjodohan kartu sinonim/antonim** dan pemutaran audio pelafalan baku berjalan identik.
* **Penerapan Modular**: Dibuat satu *External Events* bernama **`LogikaVerifikasiKartu`** berisi grup `Cek Pasangan Cocok` dan `Cek Pasangan Keliru`. Kelima *scene* bab cukup memanggil `Include external events named LogikaVerifikasiKartu`.

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ // EXTERNAL EVENT: LogikaVerifikasiKartu (BAHASA INDONESIA)                            │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ ▼ [GROUP] EVALUASI KESESUAIAN ANTONIM/SINONIM                                          │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│ CONDITIONS                                │ ACTIONS                                    │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ The collision between KartuKata and       │ Change the animation of KartuKata to       │
│ KotakCocok is true                        │ "JawabanBenar"                             │
│ Trigger once while true                   │ Play sound "lafal_kata_baku.wav"           │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

### 5. Panduan Pemecahan Masalah (*Troubleshooting* Bagian E)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│          6 KENDALA MANAJEMEN LOGIKA MODULAR & CARA MENGATASINYA                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Seluruh Event Tiba-Tiba Tidak Berjalan ──► Periksa apakah Group dalam status Disable│
│ 2. Objek Tidak Muncul di External Event   ──► Tentukan "Associated Scene" di bilah atas│
│ 3. Perubahan Logika Level 2 Tidak Muncul  ──► Lupa memasang blok "Link" di Level 2     │
│ 4. Baris Event Terbawa Saat Geser Group   ──► Baris tersebut terikat jadi child/sub    │
│ 5. Aksi di "Link" Dijalankan Dua Kali     ──► Logika tertulis ganda di Scene & External│
│ 6. Terjebak Rantai Tautan Melingkar       ──► Jangan membuat Link yang saling memanggil│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Kasus 1 — Seluruh Baris Peristiwa di Bawah Judul Grup Tiba-Tiba Mogok Tidak Jalan**:
   * *Gejala*: Saat *Preview*, semua interaksi di dalam satu grup tidak merespons apa pun.
   * *Akar Penyebab*: Grup dalam status nonaktif (*disabled*), ditandai teks tercoret atau warna pudar.
   * *Solusi*: Klik kanan judul *Event Group* → pilih **Toggle disabled / Enable event**.
2. **Kasus 2 — Saat Menulis di *External Events*, Nama Objek Tidak Muncul di Pencarian**:
   * *Gejala*: `ItemSampah` atau `TongOrganik` tidak ditemukan saat mengeklik *Add condition*.
   * *Akar Penyebab*: Berkas *External Events* belum ditautkan ke adegan rujukan (*Associated Scene*).
   * *Solusi*: Klik menu pemilihan *Associated Scene* di bagian atas jendela *External Events*, lalu pilih `GameplayScene`.
3. **Kasus 3 — Memperbaiki Aturan di *External Events*, tetapi Level 2 Tetap Memakai Logika Lama**:
   * *Gejala*: Level 1 sudah berubah sesuai revisi, sedangkan Level 2 tidak ikut terbarukan.
   * *Akar Penyebab*: Di `LevelKantin (Events)` masih tersimpan salinan event lama dan belum terpasang baris **`Link`** yang benar.
   * *Solusi*: Hapus salinan event manual lama di Level 2, lalu sisipkan blok **Link** menuju `LogikaGlobalPilahSampah`.
4. **Kasus 4 — Niat Memindahkan Satu Baris, tetapi Lima Baris Lain Ikut Bergeser**:
   * *Gejala*: Menyeret satu event membuat beberapa event di bawahnya ikut berpindah.
   * *Akar Penyebab*: Baris-baris tersebut terikat sebagai *Sub-events* (*child*) di bawah baris induk yang diseret.
   * *Solusi*: Seret baris anak sedikit ke kiri (*un-indent*) agar kembali sejajar sebagai event mandiri sebelum memindahkan induknya.
5. **Kasus 5 — Poin Bertambah Dobel & Suara Benturan Berbunyi Bergema Dua Kali**:
   * *Gejala*: Saat apel menyentuh tong, efek suara berbunyi ganda tumpang tindih.
   * *Akar Penyebab*: Logika tabrakan masih tertinggal di `GameplayScene (Events)` **sekaligus** tertulis di dalam *External Events* yang ditautkan via `Link` (eksekusi ganda).
   * *Solusi*: Pilih satu lokasi saja—hapus blok lokal di `GameplayScene` bila sudah dipindahkan ke *External Events*.
6. **Kasus 6 — Proyek Galat / Macet Saat Dimuat Akibat Tautan Sirkular (*Circular Link*)**:
   * *Gejala*: Game gagal dimuat atau macet seketika saat membuka adegan.
   * *Akar Penyebab*: *External Event A* memuat `Link` ke *External Event B*, dan *External Event B* memuat `Link` balik ke *External Event A*.
   * *Solusi*: Jaga alur tautan selalu **satu arah**: `Scene → Link → External Events`. Hindari tautan melingkar!

---

### 6. Tabel Ringkasan & Komparasi Manajemen Logika GDevelop 5

| Instrumen Manajemen | Letak Akses di Antarmuka | Karakteristik Eksekusi Mesin | Kapan Digunakan dalam Desain Game Edukatif? |
| :--- | :--- | :--- | :--- |
| ***Event Group*** | Bilah Alat (*Toolbar*) *Events Editor* (`Shift + W`) | Dibaca normal (*Top-to-Bottom*); dapat dilipat & di-*disable*. | Mengelompokkan 5–20 baris peristiwa berdasarkan tema (UI, Gravitasi, Evaluasi). |
| ***Comment*** | Bilah Alat (*Toolbar*) *Events Editor* (`Shift + W`) | Diabaikan sepenuhnya oleh mesin (`0%` beban komputasi). | Menuliskan rasional pedagogis angka, panduan kolaborasi guru, penanda *TODO*. |
| ***External Events*** | *Project Manager* → *External events* | Berkas terpisah; wajib memilih *Associated Scene*. | Menampung logika inti pembelajaran yang dipakai bersama lintas level/adegan. |
| ***Link*** | Bilah Alat (*Toolbar*) *Events Editor* (`Shift + W`) | Menyisipkan seluruh isi *External Events* tepat di baris tautan. | Memanggil aturan global ke dalam panggung tiap level (`Level 1`, `Level 2`, `Level 3`). |

---

> **Jembatan Menuju Bagian F (Praktik Terpadu *EcoSort*) & Modul 4**:  
> Dengan tuntasnya Bagian A–E, seluruh fondasi arsitektur **Event System No-Code** Modul 3 telah Anda kuasai. Pada **Bagian F** berikut ini, kita akan merakit seluruh konsep tersebut secara utuh ke dalam proyek *EcoSort 2D* sebelum masuk ke **Modul 4** untuk menyuntikkan "otak data" berupa **5 cakupan variabel**, **skor/nyawa HUD dinamis**, **Behaviors** (*Draggable*, *Platformer*, *Health*), dan **Prefabs**.

---

### Catatan Transparansi Sumber (Bagian E)
* **Eksplisit Berdasarkan Dokumentasi & Tutorial Resmi GDevelop 5**: Fitur strukturasi *Event Groups* (termasuk pelipatan visual/*fold* dan *toggle disabled*), blok dokumentasi *Comments* yang diabaikan mesin saat eksekusi (serta batasan bahwa *Comment* & *Link* tidak memuat *sub-events*), arsitektur modular *External Events* beserta kewajiban *Associated Scene* dan konsistensi nama objek/*Global Objects*, pemanggilan melalui blok *Link* (*Include external events*), aksi `Pause and start a new scene`, serta pencegahan tautan sirkular (*circular links*).
* **Adaptasi & Kontekstualisasi Desain Instruksional**: Analogi kelas (map arsip berkas ujian, *sticky notes* pada RPP, dan papan tata tertib sekolah terpusat), perancangan arsitektur multi-level *EcoSort* (`GameplayScene`, `LevelKantin`, `LevelPantai`) dengan `LogikaGlobalPilahSampah`, studi kasus kurikulum Bahasa Indonesia (*AksaraNusa: Menjodohkan Antonim & Sinonim*), serta 6 kasus *troubleshooting* manajemen logika modular bagi guru pemula.

---

## Bagian F: Penerapan Studi Kasus Modul 3 — *"EcoSort: Game Pilah Sampah"*

*Catatan: Bagian ini melanjutkan langsung proyek `EcoSort2D` (`GameplayScene`, 3 layer, dan seluruh objek visual) yang telah Anda bangun pada Modul 2. Isinya disamakan dengan halaman Unit 3.4 (`materi_modul3_sub4_ecosort.html`, revisi 2026-12-03). Nama berkas suara pada contoh Bagian A–E (misal `sfx_benar.wav`, `bgm_taman.mp3`) hanyalah ilustrasi; praktikum ini hanya memakai berkas yang ada di paket aset Modul 2.*

> **Jembatan Modul 3 → Modul 4**: Fokus Modul 3 adalah **aturan JIKA → MAKA, gerak (*forces*), seret dengan mouse/jari, tabrakan (*collision*), *sub-events*, dan kerapian *Event Sheet***. Agar peserta non-IT tidak perlu mengenal variabel dulu, praktikum ini cukup memakai **dua sampah** (Apel dan BotolPlastik) yang dibedakan lewat **nama animasinya**. **Variabel, skor/nyawa dinamis, Behavior *Draggable*, efek suara, dan *Prefabs*** dibangun pada **Modul 4**.

### 1. Persiapan Singkat Sebelum Menyusun *Event Sheet*

Buka proyek `EcoSort2D` dari Modul 2, lalu buka `GameplayScene`:
1. Pastikan objek berikut tersedia di *Objects Panel*: `LatarTaman`, `LantaiTanah`, `TongOrganik`, `TongAnorganik`, `ItemSampah`, `EfekBenar`, `PanelHUD`, `TextScore`, `TextLife`, `TextWaktu`, dan `TextPetunjuk`.
2. Letakkan **2 instans `ItemSampah`** di bagian atas `BaseLayer`:
   * Instans 1 di **X: 400, Y: 120** → di *Properties Panel* ubah kolom **Animation** menjadi **`Apel`**.
   * Instans 2 di **X: 780, Y: 120** → ubah kolom **Animation** menjadi **`BotolPlastik`**.
3. Klik tab **`GameplayScene (Events)`** untuk membuka *Event Sheet*.

> **Tips mencari kondisi/aksi**: Pada jendela *Add condition* / *Add action*, ketik nama kondisi atau aksi di kotak pencarian (misal `Collision`, `Animation`, `Add a force`) daripada menelusuri kategori satu per satu.

---

### 2. Rancangan *Event Sheet* `GameplayScene` (3 *Event Groups*)

#### Grup 1: `Mulai Permainan` (Warna Biru)
*Comment*: `// Saat layar dibuka: tampilkan petunjuk dan putar musik latar.`

```text
+------------------------------------------+--------------------------------------------------+
| CONDITIONS                               | ACTIONS                                          |
+------------------------------------------+--------------------------------------------------+
| At the beginning of the scene            | • Ubah tulisan TextPetunjuk menjadi              |
|                                          |   "Seret sampah ke tong yang tepat!"             |
|                                          | • Play a music file                              |
|                                          |   "assets/Audio/Backsound Brainfruits.mp3"       |
|                                          |   (Repeat: Yes, volume: 30)                      |
+------------------------------------------+--------------------------------------------------+
```

*(Browser biasanya menahan musik sampai pemain mengklik/menyentuh layar sekali. Itu normal, bukan kesalahan.)*

---

#### Grup 2: `Gerak Jatuh & Seret` (Warna Hijau)
*Comment*: `// Sampah jatuh pelan; pemain menyeretnya dengan mouse atau jari.`

```text
+------------------------------------------+--------------------------------------------------+
| CONDITIONS                               | ACTIONS                                          |
+------------------------------------------+--------------------------------------------------+
| (Aturan A — tanpa kondisi)               | • Add a force to ItemSampah                      |
|                                          |   X: 0, Y: 60, Instant                           |
|                                          | • Rotate ItemSampah: 20 deg/second               |
+------------------------------------------+--------------------------------------------------+
| (Aturan B)                               | • Position of ItemSampah:                        |
| The cursor/touch is on ItemSampah        |   X = CursorX() - ItemSampah.Width() / 2         |
| Mouse button pressed or touch held (Left)|   Y = CursorY() - ItemSampah.Height() / 2        |
+------------------------------------------+--------------------------------------------------+
```

*(Aturan B adalah cara seret sederhana. Di Modul 4 aturan ini diganti Behavior `Draggable` yang lebih halus.)*

---

#### Grup 3: `Logika Pemilahan` (Warna Oranye)
*Comment*: `// Benar: efek + tong terbuka + sampah hilang. Salah: pesan koreksi + sampah kembali ke atas.`

**A. Tong Hijau (`TongOrganik`):**

```text
[EVENT INDUK]
  Condition : Collision — ItemSampah dan TongOrganik
  │
  ├── [SUB-EVENT 1 — BENAR]
  │     Condition : Animation (by name) of ItemSampah = "Apel"
  │                 Trigger once while true
  │     Actions   : 1. Create object EfekBenar at ItemSampah.X(), ItemSampah.Y()
  │                 2. Animation (by name) of TongOrganik = "Terbuka"
  │                 3. Delete the object ItemSampah
  │                 4. Wait 1 seconds
  │                 5. Animation (by name) of TongOrganik = "Idle"
  │
  └── [SUB-EVENT 2 — KOREKSI]
        Condition : [INVERT] Animation (by name) of ItemSampah = "Apel"
                    Trigger once while true
        Actions   : 1. Ubah tulisan TextPetunjuk menjadi
                       "Itu sampah anorganik. Coba Tong Biru!"
                    2. Y position of ItemSampah = 120
```

**B. Tong Biru (`TongAnorganik`) — salin blok A, lalu ganti:**
* `TongOrganik` → `TongAnorganik`
* `"Apel"` → `"BotolPlastik"`
* Pesan koreksi → `"Itu sampah organik. Coba Tong Hijau!"`

**C. Sampah jatuh ke tanah (`LantaiTanah`):**

```text
+------------------------------------------+--------------------------------------------------+
| CONDITIONS                               | ACTIONS                                          |
+------------------------------------------+--------------------------------------------------+
| Collision — ItemSampah dan LantaiTanah   | • Y position of ItemSampah = 120                 |
|                                          | • Ubah tulisan TextPetunjuk menjadi              |
|                                          |   "Sampah jatuh ke tanah. Ayo pilah lagi!"       |
+------------------------------------------+--------------------------------------------------+
```

> **Mengapa cukup nama animasi?** Kondisi *Invert* "bukan Apel" hanya tepat karena di layar hanya ada dua sampah. Bila nanti ada Daun, Tulang, dan lainnya, kita memakai penanda jenis (variabel) pada Modul 4.

---

### 3. Merapikan dengan ***External Events*** + ***Link***
1. **Project Manager → External events** → buat lembar baru **`LogikaPemilahanEcoSort`**, pilih *Associated scene*: `GameplayScene`.
2. Di `GameplayScene (Events)`, klik kanan **Grup 3** → *Cut*, lalu buka `LogikaPemilahanEcoSort` → *Paste*.
3. Kembali ke `GameplayScene (Events)`, tekan **`Shift + W`** → pilih **Link** → pilih `LogikaPemilahanEcoSort`.
4. Saat kelak membuat `GameplayLevel2`, cukup tambahkan satu blok `Link` yang sama tanpa menyalin ulang aturan pemilahan.

---

### 4. Ceklis Verifikasi *Preview* (Akhir Praktik Modul 3)

Klik tombol **Preview (▶)** dan uji skenario berikut:
- [ ] Saat layar dibuka, `TextPetunjuk` menampilkan petunjuk dan musik latar berputar (setelah klik/sentuh pertama).
- [ ] Kedua sampah jatuh pelan sambil berputar, dan hanya sampah yang disentuh yang ikut terseret.
- [ ] Apel ke Tong Hijau: efek bintang muncul sekali, tutup tong terbuka lalu menutup kembali, dan apel hilang.
- [ ] Botol ke Tong Biru: hasilnya sama seperti di atas.
- [ ] Sampah ke tong yang salah atau jatuh ke tanah: pesan koreksi muncul sekali dan sampah kembali ke atas.
- [ ] *Event Sheet* tersusun dalam 3 *Event Groups* dengan *Comments*, dan Grup 3 sudah dipindah ke *External Events* + *Link*.

---

## Bagian G: Evaluasi Pemahaman dan Panduan Penuntasan Tugas 2

### 1. Latihan Kuis Pemahaman Modul 3 (12 Soal Pilihan Ganda)

#### Soal 1 (Pola Dasar *Event System*)
Dalam *Event Sheet* GDevelop, sebuah blok *Event* tersusun atas dua sisi utama. Bagaimana hubungan eksekusi antara sisi kiri (*Conditions*) dan sisi kanan (*Actions*)?
* **A.** Aksi di sisi kanan selalu dijalankan lebih dahulu sebelum memeriksa kondisi di sisi kiri.
* **B.** Jika seluruh kondisi di sisi kiri bernilai benar (*true*), maka aksi di sisi kanan akan dieksekusi (*If → Then*).
* **C.** Kondisi di sisi kiri hanya berfungsi sebagai catatan teks dan tidak memengaruhi jalannya game.
* **D.** Setiap blok event hanya boleh berisi maksimal satu kondisi dan satu aksi.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: *Event System* GDevelop bekerja dengan pola logika modular *If (Conditions) → Then (Actions)* dengan konjungsi AND bawaan.

#### Soal 2 (Urutan Eksekusi *Top-to-Bottom*)
Pada satu blok event *Collision* antara `ItemSampah` dan `TongOrganik`, seorang guru menyusun urutan aksi berikut: (1) `Delete ItemSampah`, lalu (2) `Create object EfekBenar at ItemSampah.X(), ItemSampah.Y()`. Akibatnya, partikel bintang selalu muncul di pojok kiri atas `(0, 0)`, bukan di lokasi sampah. Apa penyebab dan perbaikannya?
* **A.** `EfekBenar` harus diubah menjadi objek `Tiled Sprite`.
* **B.** Eksekusi berjalan dari atas ke bawah (*top-to-bottom*); karena `ItemSampah` sudah dihapus pada baris 1, koordinatnya hilang saat baris 2 dijalankan. Solusinya: letakkan aksi `Delete ItemSampah` di urutan paling bawah.
* **C.** *Camera zoom* terlalu kecil sehingga partikel bergeser ke kiri atas.
* **D.** *Event Group* sedang dalam keadaan dilipat (*folded*).
* **Kunci Jawaban**: **B**  
  *Pembahasan*: GDevelop membaca event dan daftar aksi berurutan dari atas ke bawah; penghapusan objek harus dilakukan setelah koordinat atau datanya selesai digunakan.

#### Soal 3 (*Object Picking*)
Terdapat 6 instans `ItemSampah` di kanvas. Guru membuat event dengan kondisi `ItemSampah is in collision with TongOrganik` dan aksi `Delete ItemSampah`. Saat hanya satu instans apel yang menyentuh tong, apa yang terjadi pada 5 instans sampah lainnya?
* **A.** Keenam instans terhapus bersamaan karena berasal dari *Object* yang sama.
* **B.** Kelima instans lainnya tetap aman melayang karena mekanisme *Object Picking* hanya memilih instans yang sedang bertabrakan dengan `TongOrganik`.
* **C.** Kelima instans lainnya berubah otomatis menjadi `TongOrganik`.
* **D.** Game otomatis berhenti (*crash*) karena jumlah instans lebih dari satu.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: *Object Picking* menyaring secara otomatis hanya instans yang memenuhi kondisi agar aksi tidak mengganggu instans lain.

#### Soal 4 (`Trigger once while true`)
Seorang guru memasang kondisi `KartuMateri is in collision with ZonaBenar` dengan aksi memutar suara `sukses.wav` dan menambah poin. Saat kartu menyentuh zona selama 1 detik, terdengar dengungan suara rusak (*audio glitch*) dan poin melonjak drastis. Kondisi pengaman apa yang lupa ditambahkan?
* **A.** `At the beginning of the scene`.
* **B.** `Invert condition`.
* **C.** `Trigger once while true`.
* **D.** `Change camera zoom`.
* **Kunci Jawaban**: **C**  
  *Pembahasan*: Evaluasi 60 FPS menjalankan aksi 60 kali per detik selama tabrakan berlangsung; `Trigger once while true` mengunci eksekusi agar terjadi tepat satu kali.

#### Soal 5 (`At the beginning of the scene`)
Manakah kombinasi aksi yang paling tepat diletakkan di bawah kondisi `At the beginning of the scene`?
* **A.** Menggerakkan karakter ke kanan saat tombol panah ditekan siswa.
* **B.** Menyetel posisi/zoom kamera awal, mengatur teks skor awal, menyembunyikan panel jeda, dan memutar musik latar.
* **C.** Mendeteksi apakah `ItemSampah` sedang bertabrakan dengan `TongOrganik`.
* **D.** Menambahkan *instant force* agar objek terus jatuh ke bawah sepanjang permainan.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: `At the beginning of the scene` hanya berjalan satu kali pada frame pertama saat adegan dibuka, sehingga tepat untuk inisialisasi awal.

#### Soal 6 (Pengendalian Kamera & *Layer*)
Guru ingin memberikan efek sorotan *zoom in* (`1.4×`) pada arena laboratorium saat siswa mengamati objek mikroskop, namun papan skor (`TextScore`) di pojok layar harus tetap berukuran normal dan tidak terpotong. Bagaimana pengaturan yang benar?
* **A.** Ubah *camera zoom* pada `UILayer` menjadi `1.4` dan biarkan `BaseLayer` tetap `1`.
* **B.** Letakkan seluruh objek termasuk `TextScore` di `BaseLayer`, lalu ubah *camera zoom* menjadi `1.4`.
* **C.** Pastikan `TextScore` berada di `UILayer`, lalu jalankan aksi `Change camera zoom` sebesar `1.4` hanya pada `BaseLayer`.
* **D.** Nonaktifkan `UILayer` saat efek *zoom* berjalan.
* **Kunci Jawaban**: **C**  
  *Pembahasan*: Memisahkan `UILayer` dengan kamera statis (`zoom = 1`) menjaga keterbacaan HUD sementara kamera `BaseLayer` bebas diperbesar atau digeser.

#### Soal 7 (Input *Mouse and Touch*)
Agar kartu soal di game edukatif hanya terpindah ketika siswa benar-benar menekan/menyentuh kartu tersebut (bukan sekadar kursor melintas di atasnya), kombinasi kondisi manakah yang tepat?
* **A.** Hanya `The cursor/touch is on KartuSoal`.
* **B.** `The cursor/touch is on KartuSoal` **DAN** `Mouse button pressed or touch held` dalam satu blok event yang sama.
* **C.** `At the beginning of the scene` **DAN** `Key Space is released`.
* **D.** Event tanpa kondisi (*unconditioned event*).
* **Kunci Jawaban**: **B**  
  *Pembahasan*: Konjungsi AND bawaan memastikan aksi hanya berjalan jika posisi kursor/sentuhan tepat di atas kartu bersamaan dengan tekanan tombol/jari.

#### Soal 8 (*Sub-Events*)
Mengapa pemisahan logika jawaban benar (animasi ItemSampah = `"Apel"`) dan koreksi (kondisi yang sama di-*Invert*) sebaiknya diletakkan sebagai ***Sub-events*** di bawah kondisi induk `ItemSampah is in collision with TongOrganik`?
* **A.** Karena *sub-event* otomatis membuat warna sprite berubah menjadi hijau.
* **B.** Karena *sub-event* hanya diperiksa saat kondisi induk terpenuhi (hemat performa), mencegah penulisan ulang kondisi tabrakan, dan mewarisi hasil *Object Picking* dari event induk.
* **C.** Karena GDevelop melarang penggunaan dua kondisi di dalam satu event standar.
* **D.** Karena *sub-event* otomatis dibagikan ke semua *scene* lain tanpa *Link*.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: *Sub-events* menata percabangan secara hierarkis, efisien secara komputasi, dan meneruskan seleksi instans dari induk ke anak.

#### Soal 9 (*For each object* vs. *Repeat*)
Pada permainan *EcoSort*, dua objek `ItemSampah` dapat menyentuh `TongOrganik` pada frame yang persis sama, dan guru ingin memastikan efek partikel `EfekBenar` serta evaluasi jenis dijalankan terpisah untuk **masing-masing instans** sampah tersebut. Sementara itu, di awal babak guru ingin langsung memunculkan 5 objek bintang indikator secara otomatis dalam satu frame. Pasangan blok perulangan manakah yang paling tepat?
* **A.** `Repeat` untuk masing-masing instans sampah, dan `For each object` untuk memunculkan 5 bintang.
* **B.** `For each object` (`ItemSampah`) untuk memproses tiap instans sampah secara individual, dan `Repeat (5 times)` di bawah `At the beginning of the scene` untuk memunculkan 5 bintang.
* **C.** Keduanya cukup memakai *Comment*.
* **D.** Keduanya cukup memakai `Unconditioned Event` tanpa syarat.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: `For each object` mengiterasi setiap instans aktif suatu objek secara mandiri, sedangkan `Repeat` mengulang blok aksi sejumlah `N` kali dalam satu frame.

#### Soal 10 (*Instant Force* vs. *Permanent Force*)
Seorang peserta memasang aksi `Add a permanent force (X: 0, Y: 120)` pada sebuah *unconditioned event* (tanpa kondisi) agar sampah jatuh perlahan ke bawah. Saat *Preview* dijalankan, sampah justru melesat turun sangat cepat seperti roket. Mengapa hal ini terjadi dan apa solusinya?
* **A.** Nilai `Y: 120` seharusnya negatif (`-120`).
* **B.** Gaya permanen terus menumpuk 60 kali setiap detik saat dipasang di event tanpa kondisi (*runaway acceleration*). Solusinya: ganti menjadi ***Instant Force*** (`X: 0, Y: 120`) agar kecepatan jatuh tetap konstan.
* **C.** `ItemSampah` belum diletakkan pada `BackgroundLayer`.
* **D.** Musik latar membuat gravitasi layar menjadi dua kali lipat.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: Event kontinu setiap frame harus menggunakan *Instant Force* (berlaku 1 frame saja), sedangkan *Permanent Force* hanya untuk pemicu sekali jalan.

#### Soal 11 (Sistem Koordinat & Rotasi)
Pada sistem koordinat dan sudut GDevelop 5, jika guru ingin menggerakkan sebuah objek ke arah **atas-kanan secara diagonal**, kombinasi tanda nilai gaya sumbu `(X, Y)` yang benar adalah…
* **A.** `X` positif (`+`), `Y` positif (`+`).
* **B.** `X` negatif (`-`), `Y` positif (`+`).
* **C.** `X` positif (`+`), `Y` negatif (`-`).
* **D.** `X` negatif (`-`), `Y` negatif (`-`).
* **Kunci Jawaban**: **C**  
  *Pembahasan*: Sumbu `+X` mengarah ke kanan, sedangkan sumbu `+Y` mengarah ke bawah—sehingga arah ke atas memerlukan nilai `Y` negatif (`-`).

#### Soal 12 (Modularitas *External Events* & *Link*)
Guru merancang game edukatif dengan 4 level (`Level1` sampai `Level4`) yang seluruhnya memakai aturan pemilahan objek dan kontrol jeda yang sama. Fitur apa di GDevelop yang paling efisien agar logika tersebut cukup ditulis satu kali dan mudah diperbaiki tanpa menyalin-tempel ke 4 *scene*?
* **A.** Menulis seluruh logika di dalam kotak *Comment*.
* **B.** Menyimpan logika bersama di dalam ***External Events*** lalu memanggilnya di tiap *scene* menggunakan blok ***Link***.
* **C.** Mengubah seluruh objek menjadi *Bitmap Text*.
* **D.** Menggandakan berkas proyek menjadi 4 folder berbeda.
* **Kunci Jawaban**: **B**  
  *Pembahasan*: *External Events* yang dihubungkan dengan *Link event* menyediakan modularitas sejati lintas *scene* dan mempermudah pemeliharaan proyek.

#### Kunci Jawaban Singkat
1. **B** | 2. **B** | 3. **B** | 4. **C** | 5. **B** | 6. **C** | 7. **B** | 8. **B** | 9. **B** | 10. **B** | 11. **C** | 12. **B**

---

### 2. Panduan Praktik Modul 3 (Penuntasan Tugas 2: Prototipe Mekanika Interaksi Dasar & *Event Sheet* Modular)

#### A. Petunjuk Pengerjaan
Melanjutkan proyek **EcoSort 2D** hasil Tahap 1 di Modul 2 (atau proyek GDD mandiri Anda dengan cakupan setara), selesaikan **Tugas 2 secara utuh** dengan melengkapi hal-hal berikut:
1. **Inisialisasi Adegan**: Buat grup `Inisialisasi Scene` dengan kondisi `At the beginning of the scene` untuk mengatur kamera (`BaseLayer`), teks awal HUD, dan audio latar.
2. **Gerak & Interaksi Input**: Terapkan gerak objek menggunakan ***Instant Force*** (dan/atau *Permanent Force* + `Stop the object` bila relevan dengan mekanik Anda) serta rotasi halus, ditambah minimal satu pemicu input pemain (*Keyboard* atau *Mouse and touch*).
3. **Deteksi *Collision*, *Sub-Events*, & Perulangan**: Bangun mekanika interaksi inti (seperti `Logika Pemilahan` pada *EcoSort*) menggunakan kondisi *Collision*, percabangan ***Sub-events*** (minimal cabang respon Benar dan respon Salah/*graceful failure*), proteksi **`Trigger once while true`**, serta penerapan **`For each object`** (dan opsional `Repeat` saat inisialisasi).
4. **Manajemen & Modularitas**: Organisasikan seluruh *Event Sheet* dengan ***Event Groups*** berwarna/berlabel jelas, sertakan minimal **3 *Comments*** penjelas niat logika/pedagogis, dan ekstrak minimal satu kelompok logika inti ke dalam ***External Events*** yang terhubung melalui blok ***Link***.
5. **Pengujian & Dokumentasi**: Uji seluruh alur melalui tombol **Preview (▶)** hingga bebas dari *bug* 60 FPS (tidak ada lonjakan eksekusi berulang, tidak ada *audio glitch*, dan objek terhapus rapi), lalu kumpulkan berkas proyek GDevelop (`.json` + folder `assets/`) beserta tangkapan layar *Event Sheet* & demonstrasi *Preview*.

#### B. Rubrik Penilaian Tugas 2 Terpadu — Modul 2 & 3 (Skala 100 Poin)

| Kriteria Penilaian | Bobot | Sangat Baik (86–100) | Baik (71–85) | Cukup (56–70) | Perlu Perbaikan (≤ 55) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1. Fondasi Panggung, *Layers*, & Objek 2D/UI (Integrasi Modul 2)** | **20%** | Resolusi proporsional; 3 *layer* rapi (`BackgroundLayer` terkunci, `BaseLayer`, `UILayer`); *Sprite* beranimasi + *Custom Collision Mask* & komponen UI terbaca tajam. | Panggung, *layer*, dan objek 2D/UI berfungsi baik dengan 1–2 kekurangan minor pada kerapian *Z-Order* atau *collision mask*. | Sebagian objek masih salah *layer* atau penamaan belum konsisten, namun panggung tetap dapat dimainkan. | Tata letak berantakan, elemen UI tertutup gameplay, atau aset rusak saat *Preview*. |
| **2. Ketepatan Logika *Event System*, Input, & Proteksi 60 FPS** | **30%** | `At the beginning of the scene`, input (*keyboard/mouse-touch*), *Collision*, *Object Picking*, dan `Trigger once while true` bekerja presisi; urutan *top-to-bottom* tepat tanpa bug berulang atau *audio glitch*. | Mekanika utama dan input berjalan sesuai tujuan, namun masih ada 1 kasus tepi kecil (misal urutan aksi atau suara sedikit tumpang-tindih). | Interaksi dasar jalan, tetapi muncul bug 60 FPS (aksi terpanggil berulang) atau salah satu interaksi belum merespons. | Logika event tidak berjalan sesuai rancangan atau banyak bug yang menghentikan alur permainan. |
| **3. Penerapan Alur Bertingkat (*Sub-Events*, *Loops*) & Sistem Gerak (*Forces*)** | **25%** | *Sub-events* memisahkan cabang benar/salah secara efisien; *For each object* (dan/atau *Repeat*) diterapkan tepat guna; *Instant* vs. *Permanent Force* serta rotasi menghasilkan gerak mulus & terkendali. | *Sub-events* dan *forces* bekerja baik, namun penggunaan *For each object* atau penyeimbangan kecepatan gerak masih bisa dioptimalkan. | Semua logika masih datar (tanpa *sub-events*) atau terdapat kekeliruan minor pada pemilihan *instant/permanent force*. | Objek melesat tak terkendali (*runaway acceleration*) atau gerak/cabang evaluasi belum terimplementasi. |
| **4. Manajemen, Dokumentasi, & Modularitas Logika** | **25%** | Seluruh *Event Sheet* tertata dalam *Event Groups* tematik, dilengkapi *Comments* bermakna, serta berhasil memisahkan logika inti ke *External Events* yang terhubung via *Link*. | *Event Groups* dan *Comments* rapi; *External Events* sudah dibuat namun masih ada sebagian logika inti yang belum termodularisasi penuh. | Hanya menggunakan *Event Groups* atau *Comments* saja tanpa menerapkan *External Events* dan *Link*. | Seluruh event menumpuk datar tanpa grup, tanpa komentar, dan tanpa struktur modular. |

---

## Catatan Transparansi Sumber

* **Berdasarkan `MEMORY.md` & Berkas Proyek yang Sudah Ada**: Pokok bahasan 5 pilar Modul 3 merujuk langsung pada sintesis Silabus 5 Modul (`MEMORY.md` Bagian 10, baris 317–328); studi kasus berkesinambungan *EcoSort* Modul 3 merujuk pada `MEMORY.md` Bagian 11 (baris 411–428); konsep dasar *If/Then*, evaluasi 60 FPS, konjungsi AND, *Object Picking*, *Mouse and touch*, *Collision*, dan `Trigger once while true` selaras dengan `MEMORY.md` Bagian 7 (baris 190–195) serta `materi_bagian3_sub2.html`.
* **Verifikasi Dokumentasi Resmi GDevelop 5**: Detail operasional *Sub-events*, *Repeat* dan *For each object* (*loops*), *Event Groups*, *Comments*, *External Events* & *Link events*, *Camera zoom* di bawah `At the beginning of the scene`, serta pembedaan perilaku *Instant Force* vs. *Permanent Force* (dan pemisahannya dari *Physics 2.0*) diverifikasi langsung terhadap dokumentasi resmi `wiki.gdevelop.io`.
* **Adaptasi Pedagogis Pelatihan**: Diagram alur 60 FPS, skema visual koordinat & sudut, tabel 5 *troubleshooting* Event System, penyelarasan jembatan *EcoSort* Modul 3 → Modul 4, 12 soal kuis pemahaman, serta rubrik penilaian Tugas 2 terpadu disusun sebagai pengayaan instruksional agar konsisten dengan pola `materi_modul1.md` dan `materi_modul2.md`.

---

## Daftar Referensi Utama Modul 3

1. **GDevelop Documentation — Events Editor & Events Reference.** https://wiki.gdevelop.io/gdevelop5/interface/events-editor/
2. **GDevelop Documentation — Events (Standard, Sub-events, Repeat, For Each Object, Groups, Comments, Link).** https://wiki.gdevelop.io/gdevelop5/events/
3. **GDevelop Documentation — External Events (Modular & Reusable Logic).** https://wiki.gdevelop.io/gdevelop5/events/link/
4. **GDevelop Documentation — Base Object Actions (Instant & Permanent Forces, Angles, Rotation) & Layers/Cameras.** https://wiki.gdevelop.io/gdevelop5/all-features/common-actions/
5. **GDevelop Official Tutorials.** *No-Code Game Logic in GDevelop — Beginner Tutorial* & *Basic Game Making Concepts.* https://wiki.gdevelop.io/gdevelop5/tutorials/basic-game-making-concepts/
6. **Plass, J. L., Homer, B. D., & Kinzer, C. K. (2015).** Foundations of game-based learning. *Educational Psychologist, 50*(4), 258–283. (Landasan umpan balik konstruktif dan *graceful failure* dalam merancang respons interaksi game edukatif.)
