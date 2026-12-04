# Materi Modul 4: Variabel Praktis, Behaviors Siap Pakai, Audio/Timer, & Mekanika Kuis

**Microcredential:** Pengembangan Game Edukatif Berbasis GDevelop  
**Versi Kurikulum:** 5 Modul Ramah Non-IT (Studi Kasus Berkesinambungan: *EcoSort 2D*)  
**Asesmen Berbobot Modul 4:** Kuis Pilihan Ganda (23 soal, *auto-graded* di Open edX; soal 21–23 berlevel C4 untuk CP 4.5); praktikum *EcoSort 2D* bersifat verifikasi mandiri (*self-check*) dan dilanjutkan ke Proyek Akhir (Modul 5).

---

## Ringkasan Modul 4

- **Tujuan Modul:** Peserta mampu mengelola data permainan menggunakan **3 cakupan variabel inti** (*Scene*, *Global*, *Object*), memasang **Behaviors siap pakai** (*Draggable*, *Tween*, *Health/Platformer*) serta *Object Group*, menambahkan **audio umpan balik & batas waktu (*Timer*)**, dan merakit **mekanika kuis edukatif, sistem nyawa, serta transisi *Game Over*** pada proyek *EcoSort 2D* tanpa rekayasa ekstensi pemrograman tingkat lanjut.
- **Progresi Bloom (revisi 4 Desember 2026):** CP 4.1–4.4 berlevel C3; ditambah **CP 4.5 (C4): Menganalisis keselarasan mekanika & tujuan belajar** dengan MDA, DPE, dan LM–GM pada *EcoSort 2D* dan draf GDD Tugas 1 (tabel LM–GM 4 kolom + 3 pertanyaan + catatan minimal satu keputusan desain untuk direvisi di Proyek Akhir), di `materi_modul4_sub4_ecosort.html` bagian 08 (*self-check*, tidak diunggah).
- **Struktur 4 Unit Ramah Non-IT:**
  1. **Unit 4.1:** Arsitektur Variabel Praktis (3 Cakupan Inti) & Layar HUD Dinamis
  2. **Unit 4.2:** *Behaviors* Siap Pakai, *Object Group*, Audio Umpan Balik, & *Timer*
  3. **Unit 4.3:** Konstruksi Kuis Edukatif, Sistem Nyawa, *Game Over*, & Transisi *Scene*
  4. **Unit 4.4:** Praktikum *EcoSort 2D*: Skor, Nyawa, *Draggable*, Audio, & Kuis Refleksi

---

## Bagian A (Unit 4.1): Arsitektur Variabel Praktis (3 Cakupan Inti) & HUD Dinamis

### 1. Apa Itu Variabel? (Analogi Ramah Pendidik)
Dalam pengembangan game dengan GDevelop 5, **variabel** dapat dianalogikan sebagai **"kotak penyimpanan pintar" berlabel** untuk mencatat data permainan yang terus berubah selama siswa bermain—seperti skor kuis, sisa waktu, sisa nyawa, atau status pemain:
- Kotak berlabel `Score` menyimpan angka skor yang naik setiap jawaban benar.
- Kotak berlabel `Life` menyimpan sisa kesempatan/nyawa siswa.
- Kotak berlabel `SisaWaktu` mencatat sisa detik permainan.
- Kotak berlabel `Jenis` pada objek sampah menyimpan label teks `"Organik"` atau `"Anorganik"`.

### 2. Tiga Tipe Data Utama Variabel
GDevelop 5 mendukung tiga tipe data mendasar yang paling sering digunakan dalam pembuatan media pembelajaran interaktif:
1. **Number (Angka):** digunakan untuk menyimpan nilai numerik (positif, negatif, atau desimal), misalnya nilai skor `100` (`Score`), nyawa `3` (`Life`), sisa detik `60` (`SisaWaktu`), atau `NomorSoal` (`1`). Variabel ini dapat dikenai operasi matematika langsung seperti penjumlahan atau pengurangan.
2. **Text / String (Teks):** digunakan untuk menyimpan huruf, kata, atau kalimat. Nilai teks statis pada ekspresi GDevelop **selalu diapit tanda kutip ganda (`"..."`)**, misalnya `"Selamat Datang!"`, nama pemain `"Budi"`, atau label kategori `"Organik"` dan `"Anorganik"`.
3. **Boolean (Sakelar Ya/Tidak):** menyimpan salah satu dari dua kondisi: **`true` (benar/aktif)** atau **`false` (salah/nonaktif)**. Tipe ini sangat cocok untuk logika biner, misalnya apakah tombol suara aktif, status `SedangMain`, atau apakah soal tertentu sudah pernah dijawab (`SudahDijawab`) agar siswa tidak bisa mengklik jawaban yang sama berkali-kali.

### 3. Tiga Lingkup (*Scope*) Variabel yang Digunakan
Agar tetap sederhana dan bebas kebingungan teknis bagi pendidik non-IT, kita fokus pada **3 lingkup inti** (*Instance* maupun *Local variable* tidak diwajibkan):

| Lingkup (*Scope*) | Analogi Ruang Kelas | Masa Hidup Data | Lokasi Pengaturan di GDevelop 5 | Contoh Penerapan |
| :--- | :--- | :--- | :--- | :--- |
| **Scene Variable** | Papan tulis di satu ruang kelas | Hidup hanya di 1 halaman/level (*Scene*) aktif; **otomatis direset/dihapus dari memori** saat berpindah ke level lain | *Scene Editor* → panel properti *Scene* / menu **Scene variables** | `SkorLevel`, `Score` (`0`), `Life` (`3`), `SisaWaktu` (`60`), `SedangMain` (`true`) |
| **Global Variable** | Buku rapor sekolah lintas kelas | Milik keseluruhan proyek game; **tetap tersimpan dan dapat diakses lintas semua level/halaman (*Scene*)** selama sesi bermain berjalan | *Project Manager* (pojok kiri atas) → **Global variables** | `GlobalHighScore` (`0`), `SkorAkhir` (`0`) |
| **Object Variable** | Stiker label yang menempel pada objek tertentu | Ditempelkan langsung pada masing-masing salinan (*instance*) objek tertentu | *Objects Panel* → klik titik tiga (`...`) atau dobel-klik objek → **Edit object variables** (tab **Variables**) | `Karakter.Nyawa`, `Karakter.Kategori`, `ItemSampah.Jenis` (`"Organik"` / `"Anorganik"`), `ItemSampah.Poin` (`10`) |

> **Aturan Emas Penamaan Variabel:** Gunakan huruf dan angka saja tanpa spasi atau simbol aneh (misalnya `SkorAkhir`, `SkorLevel`, `SisaWaktu`, `GlobalHighScore`) dengan gaya *CamelCase* agar tidak pernah menimbulkan galat sintaks ekspresi. Perhatikan pula konsistensi huruf besar/kecil karena `Score` dan `score` dianggap berbeda.

### 4. Langkah Deklarasi dan Mengubah Nilai Variabel

#### A. Cara Mendeklarasikan Variabel di Menu GDevelop 5
- **Global Variable:**
  1. Klik ikon **Project Manager** di pojok kiri atas.
  2. Pilih menu **Global variables** (pada bagian *Game settings*).
  3. Klik **Add a variable**, beri nama (misalnya `SkorAkhir`), pilih tipe data (**Number**, **Text**, atau **Boolean**), lalu isi nilai awalnya (misalnya `0`). Terakhir, klik **Apply**.
- **Scene Variable:**
  1. Buka halaman kerja *Scene*, buka panel properti *Scene* / klik menu **Scene variables**.
  2. Klik **Add a variable**, beri nama (misalnya `SkorLevel` atau `Score`), tentukan tipe datanya, dan isi nilai awal.
- **Object Variable:**
  1. Pada panel **Objects**, klik tanda titik tiga (`...`) pada objek yang diinginkan (atau klik dua kali), lalu pilih **Edit object variables** (tab **Variables**).
  2. Tambahkan variabel baru, tentukan tipe data dan nilai awalnya, lalu simpan (**Apply**).

#### B. Cara Mengubah Nilai Variabel di Lembar Logika (*Event Sheet*)
1. Pada **Event Sheet**, buat *Event* baru dan tentukan kondisinya (misalnya: *Saat karakter bersentuhan dengan koin*, atau saat `ItemSampah` masuk ke tong yang tepat).
2. Klik **Add action**.
3. Untuk *Global Variable* atau *Scene Variable*, pilih aksi **Change variable value**. Untuk *Object Variable*, pilih **Change variable value of an object**.
4. Pilih nama variabel yang sudah dibuat, pilih operator modifikasi:
   - **`+` (Add)**: menambah nilai (misalnya menambah skor `10`).
   - **`-` (Subtract)**: mengurangi nilai (misalnya mengurangi nyawa `1`).
   - **`=` (Set to)**: menyetel nilai baru atau menyalin nilai (misalnya `SkorAkhir = Score`).
5. Masukkan nilai pengubahnya (misalnya `10`), lalu klik **OK**.

### 5. Sintaks Ekspresi Menampilkan Variabel ke Text HUD (Ekspresi Baru vs. Lama)
Untuk menampilkan nilai variabel ke objek teks HUD (*Heads-Up Display*) pada `UILayer`, gunakan aksi **Modify the text** (*Change the text*) pada objek teks tersebut melalui satu *event* tanpa kondisi atau setiap kali nilai variabel berubah.

- **Sintaks Terbaru GDevelop 5 (Direkomendasikan):**
  GDevelop 5 versi modern sudah menyederhanakan pemanggilan variabel sehingga variabel dapat langsung diketikkan namanya dan digabungkan dengan teks statis menggunakan tanda tambah (`+`) tanpa pembungkus fungsi yang rumit:
  - *Scene / Global Variable (Tipe Angka)*:
    - `"Skor: " + Skor`
    - Pada proyek *EcoSort 2D*: `"Skor: " + Score`, `"Nyawa: " + Life`, `"Waktu: " + SisaWaktu`, dan `"Skor Tertinggi: " + GlobalHighScore`
  - *Object Variable (Notasi Titik `Objek.Variabel`)*:
    - `"Kategori: " + Karakter.Kategori`
    - Pada proyek *EcoSort 2D*: `"Jenis: " + ItemSampah.Jenis`
- **Perbedaan dengan Sintaks Lama (Agar Tidak Bingung Saat Membaca Tutorial Lawas):**
  - Pada versi lawas GDevelop, pengguna diwajibkan menghafal rumus pembungkus seperti `ToString(Variable(Skor))` untuk *Scene Variable*, `ToString(GlobalVariable(Skor))` untuk *Global Variable*, atau fungsi `VariableString(NamaVariabel)` khusus teks.
  - Pada sistem terbaru GDevelop 5, engine otomatis mengenali variabel yang sudah terdaftar, mendukung notasi titik (`Objek.Variabel`), dan menyatukan tipe data angka ke teks secara langsung dalam ekspresi.

### 6. Batasan *Global Variable* saat Browser Di-Refresh
Penting bagi pendidik untuk memahami cara kerja memori game di peramban (web):
- **Global Variable hanya bersifat sementara di RAM (*Runtime Memory*).** Variabel ini memang aman ketika permainan berpindah dari Scene 1 ke Scene 2 (misalnya dari `GameplayScene` ke `GameOverScene`).
- Namun, jika siswa memainkan game berbasis peramban (web) lalu menekan tombol **Refresh/Reload (F5)** atau menutup peramban, seluruh status memori game akan **terhapus dan direset kembali ke nilai awal (*Initial Value*)**.
- **Solusinya:** Jika pendidik ingin progres belajar atau nilai tertinggi (*high score*) tetap tersimpan permanen meskipun peramban di-refresh atau komputer dimatikan, data variabel harus disimpan ke media penyimpanan lokal perangkat menggunakan fitur **Storage** di GDevelop.

### 7. Cara Memantau dan Menguji Variabel via *Debugger*
Jika logika game tidak berjalan sesuai rencana (misalnya skor tidak bertambah saat jawaban benar), pendidik tidak perlu menebak-nebak nilainya:
1. Di bilah menu atas GDevelop, klik tanda panah kecil di sebelah tombol **Preview** (ikon *Play*), lalu pilih **Preview with Debugger** (atau buka menu **Debugger**).
2. Jendela *Debugger* akan terbuka berdampingan dengan game yang sedang berjalan.
3. Klik tombol **Refresh** atau jeda (**Pause**) pada *Debugger* untuk mengambil data terkini.
4. Buka tab atau bagian berikut pada panel *Inspector*:
   - **Global variables:** melihat seluruh daftar dan nilai variabel global secara *real-time*.
   - **Scene variables:** memantau variabel khusus pada halaman/level yang sedang aktif.
   - **Instances / Objects:** klik objek tertentu untuk melihat kondisi nilai dari *Object Variable*-nya secara langsung.
5. **Tip Uji Cepat:** Guru bahkan dapat **menyunting langsung** angka atau teks variabel di dalam *Debugger* saat game berjalan untuk menguji skenario tertentu (misalnya mengubah `Life` menjadi `1` untuk mengetes layar *Game Over*) tanpa perlu mengubah *Event Sheet*.

---

## Bagian B (Unit 4.2): Behaviors Siap Pakai, Object Group, Audio Web, & Scene Timer

### 1. Pemasangan & Konfigurasi *Behaviors* Siap Pakai
**Behavior** adalah kemampuan instan bawaan GDevelop yang dapat ditempelkan ke objek tanpa perlu menyusun rumus atau puluhan blok event rumit.

#### A. Langkah Memasang *Behavior* ke Objek
1. Pada panel **Objects** di sebelah kanan, klik dua kali objek yang ingin diberi kemampuan (atau klik ikon titik tiga `⋮` → pilih **Edit behaviors**).
2. Masuk ke tab **Behaviors**, lalu klik tombol **Add a behavior to the object**.
3. Pilih *behavior* yang diinginkan dari daftar, sesuaikan parameternya, lalu klik **Apply**.

#### B. Empat *Behaviors* Paling Berguna untuk Guru Non-IT
1. **Draggable & Kondisi *Invert "Is being dragged"*:**
   - **Fungsi:** memungkinkan siswa menggeser objek di layar menggunakan tetikus (*mouse*) maupun sentuhan jari (*touchscreen*)—sangat ideal untuk game pilah kategori (*EcoSort*), cocokkan benda (*drag-and-drop*), dan susun urutan.
   - **Cara Memasang Kondisi Terbalik (*Invert*):** di *Event Sheet*, klik **Add condition** → pilih objek → cari kondisi **Is being dragged** → centang **Invert condition** di bagian bawah jendela kondisi hingga muncul ikon panah merah melingkar.
   - **Dua Penerapan Praktis *Invert "Is being dragged"*:**
     1. **Mendeteksi saat benda dilepas di zona target:** *"Ketika objek SEDANG TIDAK ditarik"* (baru saja dilepas jari/mouse) + kondisi *Collision* dengan zona target → periksa apakah siswa menaruh objek di tempat yang benar.
     2. **Menjeda gerak jatuh saat diseret (di *EcoSort*):** letakkan kondisi *Invert* `ItemSampah is being dragged` pada event gerak jatuh agar sampah berhenti jatuh ketika sedang dipegang siswa.
2. **Tween (Animasi Halus Berbasis Nilai):**
   - **Fungsi:** membuat animasi pergerakan, perubahan skala/ukuran, atau pemudaran (*opacity*) secara luwes tanpa menggambar banyak *frame*.
   - **Contoh Parameter Konkret (Tombol Membal saat Muncul):**
     - Pasang behavior **Tween** pada objek tombol, lalu di *Event Sheet* tambahkan aksi **Tween Position** (*Tween X & Y position*):
       - **Tween Identifier:** `"MunculkanTombol"` *(wajib diapit tanda kutip sebagai nama pengenal unik)*.
       - **Target X / Target Y:** `400` dan `300` *(koordinat tujuan tombol)*.
       - **Easing:** `"easeOutBounce"` *(pola perlambatan yang menghasilkan efek membal/memantul saat tiba)*.
       - **Duration:** `1` detik *(atau `1000` milidetik pada versi GDevelop yang memakai satuan `ms`; perhatikan label satuan pada kolom input di layar Anda)*.
3. **Anchor (Mengunci Posisi Tombol & UI):**
   - **Fungsi:** mengunci posisi elemen HUD (tombol *Pause*, skor, nyawa) agar tetap menempel rapi di tepi layar pada resolusi laptop, tablet, maupun HP yang berbeda-beda.
   - **Cara Pengaturan:** pasang behavior **Anchor** pada objek HUD (misalnya tombol *Pause* di pojok kanan atas), lalu ubah **Right edge anchor** → **Window right** dan **Top edge anchor** → **Window top**.
4. **Platformer Character / Platform** (atau **Top-Down Movement**):
   - Opsional bagi guru yang pada Proyek Akhir ingin membuat game petualangan lompat atau jelajah peta 4/8 arah tanpa merakit gravitasi manual.
- **Ekstensi Resmi (*Reviewed Extensions*):** bila membuat game *puzzle* atau papan petak, guru dapat memasang ekstensi resmi berlabel **Reviewed** (seperti **Snap to Virtual Grid**) lewat *Project Manager → Functions/Behaviors → Search for new extensions*.

> **Catatan Kurikulum Ramah Non-IT:** Anda **tidak perlu** merancang *Custom Objects (Prefabs)* atau menulis *custom condition/expression/action* sendiri di editor ekstensi. Kombinasi **Behaviors siap pakai** + **Object Group** sudah lebih dari cukup untuk membangun game edukatif yang utuh dan profesional.

### 2. *Object Group* (Kelompok Objek): Meringkas Aturan untuk Banyak Objek Sejenis
Jika guru memiliki banyak objek berbeda dalam satu kategori (misalnya `Apel`, `Pisang`, `Daun`, atau banyak kartu soal), menyusun event tabrakan satu per satu akan sangat melelahkan.
- **Cara Membuat *Object Group*:**
  1. Di panel **Objects**, klik tab **Object groups** (ikon beberapa kotak bertumpuk).
  2. Klik **Add a group**, lalu beri nama grup yang jelas (misalnya `SemuaSoal`, `GrupSampah`, atau `SampahOrganik`).
  3. Klik ikon titik tiga (`⋮`) pada nama grup → **Edit group** → centang seluruh objek yang ingin dimasukkan ke dalam grup tersebut.
- **Keuntungan bagi Guru:** Cukup buat **1 aturan tabrakan** (misalnya: *"Jika Karakter/Tong menabrak grup `SampahOrganik`, tambah skor 10"*)—aturan otomatis berlaku untuk seluruh anggota grup!

### 3. Pengaturan Audio Web yang Nyaman di Kelas (BGM, SFX, & *Autoplay*)
Audio memperkuat umpan balik langsung (*Aesthetics / Affect*) bagi siswa asalkan konfigurasi web-nya tepat:

| Jenis Audio | Aksi di GDevelop 5 | Cara Kerja Memori | Pengaturan Disarankan |
| :--- | :--- | :--- | :--- |
| **SFX (*Sound Effects*)** | **Play a sound** | Dimuat penuh ke RAM (*fully loaded*) agar bunyi keluar instan tanpa jeda (*latency*). | Durasi singkat (1–3 detik: klik, benar, salah), `Loop = No`, volume **70–85**, wajib diberi `Trigger once while true`. |
| **BGM (*Background Music*)** | **Play a music file** | Dialirkan bertahap (*streaming*) untuk menghemat memori perangkat siswa dan mencegah game macet (*freeze*). | Musik latar panjang, `Loop = Yes`, volume pelan **25–35** agar tidak mengganggu konsentrasi membaca soal. |

- **Proteksi `Trigger once while true`:** Komputer membaca *Event Sheet* 60 kali per detik. Tanpa pembatas, suara saat tombol disentuh atau objek bertabrakan akan dipicu 60× per detik hingga berdengung bising. Selalu tambahkan **Trigger once while true** (*Add condition → Advanced*) pada setiap blok pemutar audio.
- **Format Audio Ringan untuk Web:** Gunakan format terkompresi **`.mp3`** atau **`.ogg`**. Hindari format mentah `.wav` (*uncompressed*) untuk audio panjang karena ukurannya besar dan memperlambat waktu muat (*loading*) di browser HP siswa.
- **Solusi *Browser Autoplay Policy*:** Peramban web modern (Chrome, Edge, Safari, Firefox) memblokir pemutaran audio otomatis sebelum pemain melakukan interaksi fisik pertama kali di layar.
  - **Solusi Praktis:** Buat layar pembuka (`MenuScene`) dengan tombol awal bertuliskan **"Klik Layar untuk Mulai Belajar"** / **"Mulai Bermain"**. Di *EcoSort*, klik `BtnMulai` di `MenuScene` sudah menjadi klik pertama itu, sehingga musik di `GameplayScene` langsung berbunyi.
- **Paket aset EcoSort hanya berisi musik** (`assets/Audio/Backsound Brainfruits.mp3`). Efek suara benar/salah bersifat opsional, dipakai bila peserta punya berkas `.mp3` pendek sendiri.

### 4. Logika *Scene Timer* (Hitung Mundur 1 Detik & *Spawn* Acak 2 Kategori)
**Scene Timer** adalah *stopwatch* internal bawaan GDevelop untuk mengukur jeda waktu dalam satuan detik.

#### A. Logika Hitung Mundur 1 Detik
1. Siapkan satu *Scene Variable* bertipe **Number**, misalnya `SisaWaktu` (atau `Waktu`) dengan nilai awal `60`, dan jalankan `Start (or reset) the timer "DetikMain"` pada `At the beginning of the scene`.
2. Buat baris perintah baru di *Event Sheet*:
   - **Kondisi:** **Value of a scene timer** → *Timer's name*: `"DetikMain"` *(wajib diapit tanda kutip ganda)* → *Operator*: **`>=` (Greater than or equal to)** → *Time in seconds*: `1`.
   - **Aksi:**
     1. **Change number variable** → pilih `SisaWaktu` → operator **`-` (Subtract)** → nilai `1`.
     2. **Reset a scene timer** → masukkan nama `"DetikMain"`.
   - Setiap kali *stopwatch* menyentuh 1 detik, `SisaWaktu` berkurang 1 dan *stopwatch* diulang dari `0`.

#### B. Logika Memunculkan (*Spawn*) Objek Acak dari 2 Kategori via `Random(1)`
Fungsi **`Random(1)`** di GDevelop menghasilkan angka bulat acak **`0`** atau **`1`** dengan peluang seimbang 50:50. Susun struktur **Event Utama + 2 Sub-event**:
- **Event Utama:**
  - *Kondisi:* Value of a scene timer `"SpawnSampah"` `>= 2.5` (atau `3` detik).
  - *Aksi:*
    1. `Reset a scene timer "SpawnSampah"`
    2. `Change scene variable AcakKategori = Random(1)`
- **Sub-event 1** *(Klik kanan Event Utama → Add sub-event)*:
  - *Kondisi:* `AcakKategori == 0`
  - *Aksi:* `Create object ItemSampah` di `X: RandomInRange(180, 1100)`, `Y: -40` → set animasi `"Apel"` dan Object Variable `Jenis = "Organik"`.
- **Sub-event 2** *(Sub-event kedua di bawah Event Utama)*:
  - *Kondisi:* `AcakKategori == 1`
  - *Aksi:* `Create object ItemSampah` di `X: RandomInRange(180, 1100)`, `Y: -40` → set animasi `"BotolPlastik"` dan Object Variable `Jenis = "Anorganik"`.
- *(Catatan: Fungsi `RandomInRange(180, 1100)`—atau `RandomInRange(100, 700)` untuk kanvas lebih sempit—memastikan posisi jatuh horizontal bervariasi acak sepanjang lebar layar).*
- **Aksi `Wait X seconds`:** Praktis untuk menampilkan pesan koreksi *graceful failure* selama 2 detik lalu mengosongkannya kembali (ubah tulisan `TextPetunjuk` menjadi `""`).

---

## Bagian C (Unit 4.3): Konstruksi Kuis Edukatif, Sistem Nyawa, Game Over, & Transisi Scene

*(Revisi 4 Desember 2026: contoh kuis kini bertema EcoSort, isian singkat menjadi pengayaan opsional, dan syarat Game Over memakai dua event sederhana tanpa kondisi OR.)*

### 1. Kuis Pilihan Ganda Berurutan dalam Satu *Scene*
Kuis berbasis tombol paling ramah untuk ponsel maupun laptop karena siswa tidak perlu mengetik. Semua soal memakai satu layar yang sama; tulisan soal dan tombol berganti mengikuti nomor soal. **Mulai kecil:** buat 2 soal dulu sampai berjalan.

#### A. Persiapan Objek & Variabel
1. **Objek:** `TeksSoal` (Text), `TombolA`/`TombolB`/`TombolC` (Text besar, atau *Panel Sprite* + Text seperti `BtnMulai` Modul 2), `TextUmpanBalik` (Text kosong).
2. ***Scene Variable*:** `NomorSoal` (Number, `1`), `SudahDijawab` (Boolean, `false`, berfungsi sebagai "gembok" anti-klik ganda), `SkorKuis` (Number, `0`).

#### B. Logika di *Event Sheet*
- **Langkah 1 — Tampilkan soal:**
  - `NomorSoal = 1` → ubah tulisan `TeksSoal` menjadi `"1. Kulit pisang termasuk sampah jenis apa?"`; `TombolA` = `"A. Organik"`, `TombolB` = `"B. Anorganik"`, `TombolC` = `"C. Bukan sampah"`.
  - `NomorSoal = 2` → `"2. Di EcoSort, botol plastik masuk tong..."`; `"A. Hijau"`, `"B. Biru"`, `"C. Mana saja"`.
- **Langkah 2 — Periksa jawaban (satu event per tombol):**
  - **Benar** (Soal 1, `TombolA`): *The cursor/touch is on `TombolA`* + *Mouse button released* + `NomorSoal = 1` + `SudahDijawab = false` → `SudahDijawab = true`; `SkorKuis + 50`; ubah tulisan `TextUmpanBalik` = `"Tepat! Kulit pisang mudah membusuk."`; **Wait 2 seconds**; `NomorSoal + 1`; kosongkan `TextUmpanBalik`; `SudahDijawab = false`.
  - **Keliru** (Soal 1, `TombolB`/`TombolC`): sama, tanpa tambah skor, dengan umpan balik `"Belum tepat. Kulit pisang bisa membusuk, jadi termasuk organik."`
  - Buat baris serupa dengan klik kanan → *Copy* → *Paste*, lalu ganti tombol, nomor soal, dan tulisan.
- **Langkah 3 — Akhiri kuis:** `NomorSoal > 2` → ubah tulisan `TeksSoal` = `"Kuis selesai! Nilai: " + SkorKuis`.

### 2. Pengayaan (Opsional): Kuis Isian Singkat dengan *Text Input*
Bagian ini boleh dilewati. Siswa bisa mengetik `"Anorganik"`, `"anorganik"`, atau `"anorganik "`; bagi komputer ketiganya berbeda.
- **Objek:** *Text Input* `KotakJawaban` dan tombol `TombolKirim`.
- **Event benar:** *The cursor/touch is on `TombolKirim`* + *Mouse button released* + *Compare two strings*: `ToLowerCase(KotakJawaban.Text())` = `"anorganik"` → `SkorKuis + 50`, umpan balik `"Tepat! Botol plastik itu anorganik."`, kosongkan `KotakJawaban`.
- `Trim(...)` membuang spasi di awal/akhir kata; bila tidak tersedia di versi GDevelop peserta, cukup `ToLowerCase`.
- **Cabang keliru (*graceful failure*):** salin event, aktifkan *Invert* pada pembanding, hapus aksi skor, dan tampilkan penjelasan singkat.

### 3. Logika *Game Over*, Rekor Tertinggi, & "Main Lagi"

#### A. Dua Syarat Kalah, Dua Event Sederhana
Di Grup `Akhir Permainan` (`GameplayScene`):
- `Life <= 0` → `SkorAkhir = Score`; *Change the scene to `"GameOverScene"`*.
- `SisaWaktu <= 0` → `SkorAkhir = Score`; *Change the scene to `"GameOverScene"`*.

Rekor diperiksa di `GameOverScene`: *At the beginning of the scene* + `SkorAkhir > GlobalHighScore` (dua syarat = DAN) → `GlobalHighScore = SkorAkhir`.

#### B. Alur 3 *Scene* & Reset Otomatis
1. **`MenuScene`** (*start scene*): judul, petunjuk singkat, `BtnMulai` → *Change the scene to `"GameplayScene"`*. Klik ini sekaligus membuka izin audio browser.
2. **`GameplayScene`**: arena bermain dengan *Scene Variable* `Score`, `Life`, `SisaWaktu`.
3. **`GameOverScene`**: `"Skor Kamu: " + SkorAkhir`, `"Rekor Tertinggi: " + GlobalHighScore`, kuis refleksi singkat, dan `BtnMainLagi` → *Change the scene to `"GameplayScene"`*.
- **Mengapa nilai kembali sendiri?** *Scene Variable* seperti tulisan di papan tulis yang dihapus setiap kelas selesai; saat `GameplayScene` dibuka lagi nilainya kembali ke `0`, `3`, `60`. `GlobalHighScore` (*Global Variable*) seperti buku rapor, tetap tersimpan selama game belum ditutup.

### 4. Tabel *Troubleshooting* Pemula untuk Pendidik

| No | Fitur | Gejala Masalah | Penyebab Utama | Solusi Praktis |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Variabel** | Skor bertambah puluhan hingga ratusan poin hanya dalam 1 kali sentuh/klik. | Komputer mengeksekusi logika game 60 kali per detik tanpa pembatas. Sentuhan selama sepersekian detik terbaca berulang kali. | Tambahkan kondisi **Trigger once while true** atau gunakan variabel sakelar **Boolean `SudahDijawab`** untuk mengunci aksi. |
| **2** | **Audio** | Musik/suara tidak mau berbunyi sama sekali saat game dibuka di browser. | Terhalang oleh kebijakan keamanan peramban (*Browser Autoplay Policy*) yang melarang audio otomatis sebelum ada interaksi fisik pemain. | Buat layar pembuka bertuliskan *"Klik Layar untuk Mulai"*, lalu picu pemutaran audio di bawah aksi klik/sentuhan pertama tersebut. |
| **3** | **Audio** | Suara efek tabrakan/klik terdengar berdengung keras dan tumpang-tindih. | Perintah *Play sound* terpanggil terus-menerus di setiap *frame* selama objek bertabrakan. | Masukkan kondisi **Trigger once while true** di bawah kondisi tabrakan (*collision*). |
| **4** | **Timer** | Hitung mundur waktu tidak berjalan atau objek acak tidak pernah muncul. | Lupa menyertakan aksi **Reset a scene timer** di dalam baris perintah, atau nama timer di kondisi dan di aksi berbeda penulisan tanda kutipnya. | Pastikan nama timer selalu diapit tanda kutip ganda yang sama persis (misalnya `"DetikMain"`) dan tambahkan aksi reset timer di baris yang sama. |
| **5** | **Text Input** | Jawaban benar siswa selalu dianggap salah oleh komputer. | Ada perbedaan spasi di akhir kata atau huruf besar/kecil pada teks yang diketikkan siswa. | Bungkus teks input dengan `ToLowerCase(KotakJawaban.Text())` (ditambah `Trim` bila tersedia) dan bandingkan dengan kunci jawaban huruf kecil tanpa spasi. |

---

## Bagian D (Unit 4.4): Praktikum *EcoSort 2D* Modul 4

*(Revisi 4 Desember 2026, sama dengan `materi_modul4_sub4_ecosort.html`: 6 langkah bertahap, Preview setiap selesai satu langkah. Melanjutkan Modul 3 versi ramah non-IT: 2 sampah dibedakan nama animasi, seret manual, musik `Backsound Brainfruits.mp3`.)*

### Langkah 1 — Variabel
1. **Global:** `SkorAkhir` (Number `0`), `GlobalHighScore` (Number `0`).
2. **Scene (`GameplayScene`):** `Score` (`0`), `Life` (`3`), `SisaWaktu` (`60`), `AcakKategori` (`0`).
3. **Object (`ItemSampah`):** `Jenis` (Text `"Organik"`).
4. Hapus dua instans sampah (Apel, BotolPlastik) dari kanvas; objeknya tetap di *Objects Panel* karena sampah kini dimunculkan otomatis. Label `Jenis` menggantikan cek "bukan Apel" dari Modul 3 sehingga sampah lain (Daun, Roti, Kardus) bisa ditambah tanpa mengubah aturan pemilahan.

### Langkah 2 — *Draggable*
1. Pasang Behavior **Draggable** pada `ItemSampah`.
2. Hapus **Aturan B** (seret manual `CursorX()`) di Grup 2.
3. Tambahkan kondisi `[INVERT] ItemSampah is being dragged` pada **Aturan A** (gerak jatuh Y 60 *Instant* + rotasi).

### Langkah 3 — Waktu, Kemunculan, Papan Skor
- Grup 1 (`At the beginning of the scene`): tambah `Start (or reset) a scene timer "DetikMain"` dan `"SpawnSampah"`.
- Grup baru `Waktu & Kemunculan`:
  - Timer `"DetikMain" >= 1` → `SisaWaktu - 1`; reset timer.
  - Timer `"SpawnSampah" >= 3` → reset timer; `AcakKategori = Random(1)`; SUB `AcakKategori = 0` → *Create* `ItemSampah` di `RandomInRange(180, 1100)`, `-40`, animasi `"Apel"`, `Jenis = "Organik"`; SUB `AcakKategori = 1` → sama dengan `"BotolPlastik"`, `Jenis = "Anorganik"` (aksi animasi/variabel tepat di bawah *Create* agar hanya mengenai sampah baru).
  - Tanpa kondisi → `TextScore` = `"Skor: " + Score`, `TextLife` = `"Nyawa: " + Life`, `TextWaktu` = `"Waktu: " + SisaWaktu`.

### Langkah 4 — Skor & Nyawa di `LogikaPemilahanEcoSort`
- Induk tabrakan dengan tong: tambah `[INVERT] ItemSampah is being dragged` (dinilai setelah dilepas).
- SUB benar: kondisi diganti `Jenis = "Organik"` (Tong Hijau) / `"Anorganik"` (Tong Biru); tambah `Score + 10` di atas *Delete*.
- SUB koreksi: kondisi diganti jenis lawannya; tambah `Life - 1`; `Y position = 120` diganti *Delete the object ItemSampah*.
- `LantaiTanah`: tambah `Life - 1`; `Y position = 120` diganti *Delete*.

### Langkah 5 — *Game Over*
Grup `Akhir Permainan`: dua event kembar `Life <= 0` dan `SisaWaktu <= 0` → `SkorAkhir = Score`; *Change the scene to `"GameOverScene"`*. Tips uji: nilai awal `SisaWaktu` sementara `10`.

### Langkah 6 — `MenuScene` & `GameOverScene`
1. `MenuScene` → *Set as start scene*; `BtnMulai` + *Mouse button released* → `"GameplayScene"` (klik ini juga membuka izin musik browser).
2. Objek `GameOverScene` (tombol = *Panel Sprite* `panel_hud.png` + Text seperti `BtnMulai`): `TextSkorAkhir` (440, 80), `TextHighScore` (440, 140), `TextSoalRefleksi` (200, 240) *"Botol plastik bekas minuman termasuk sampah jenis apa?"*, `BtnOrganik` (340, 320), `BtnAnorganik` (700, 320), `TextUmpanBalik` (200, 430), `BtnMainLagi` (520, 560).
3. Aturan: awal scene → tulis `"Skor Kamu: " + SkorAkhir`; awal scene + `SkorAkhir > GlobalHighScore` → `GlobalHighScore = SkorAkhir`; tanpa kondisi → `"Rekor Tertinggi: " + GlobalHighScore`; klik `BtnAnorganik` → *"Tepat! Botol plastik sulit terurai, jadi masuk Tong Biru (anorganik)."*; klik `BtnOrganik` → *"Belum tepat. Botol plastik tidak bisa membusuk, jadi termasuk anorganik."*; klik `BtnMainLagi` → `"GameplayScene"`.

### Ceklis Verifikasi Mandiri (*Self-Check*) Modul 4
1. Game terbuka di `MenuScene`; **Mulai** membawa ke `GameplayScene` dan musik berbunyi.
2. Apel dan botol muncul acak, jatuh pelan, bisa diseret, berhenti jatuh saat dipegang.
3. Dilepas di tong benar: skor +10; di tong salah atau jatuh ke tanah: nyawa −1 dan pesan koreksi.
4. Waktu turun tiap detik; nyawa atau waktu habis → `GameOverScene`.
5. Skor dan rekor tampil; kuis refleksi memberi penjelasan; **Main Lagi** mulai ulang dengan skor 0, nyawa 3, waktu 60.

**Kendala umum:** sampah tidak muncul (nama timer beda / lupa reset), botol selalu organik (aksi `Jenis` tidak tepat di bawah *Create*), HUD tidak berubah (ejaan `Score`/`Life`), langsung *Game Over* (nilai awal `Life`/`SisaWaktu` masih 0).

---

## Referensi Utama Modul 4
1. GDevelop Documentation — *Variables (Scene, Global, Object)*: https://wiki.gdevelop.io/gdevelop5/all-features/variables/
2. GDevelop Documentation — *Behaviors (Draggable, Tween, Anchor)*: https://wiki.gdevelop.io/gdevelop5/behaviors/
3. GDevelop Documentation — *Timers & Audio*: https://wiki.gdevelop.io/gdevelop5/all-features/timers-and-time/
4. Plass, J. L., Homer, B. D., & Kinzer, C. K. (2015). *Foundations of game-based learning*. Educational Psychologist, 50(4), 258–283.
