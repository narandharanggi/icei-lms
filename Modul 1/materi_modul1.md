# Materi Modul 1: Fondasi Pedagogi, Kerangka Kerja Game (MDA & DPE), dan Penyusunan Dokumen Desain (GDD)

Terakhir diperbarui: 25 November 2026 (Asia/Jakarta).  
Bagian dari: **Silabus Microcredential — Pengembangan Game Edukatif Berbasis GDevelop (5 Modul)**.  
Sasaran audiens materi: Guru, dosen, pengembang instruksional, dan mahasiswa tingkat pemula (**tanpa istilah teknis pemrograman maupun *game engine***).

---

## Ringkasan Modul 1

* **Tujuan Modul**: Mengintegrasikan tujuan pembelajaran ke dalam aturan permainan formal serta mendokumentasikannya ke dalam cetak biru produksi game edukasi.
* **Pokok Bahasan**:
  1. **Prinsip Game-Based Learning (GBL)**: Menghubungkan ranah kognitif, motivasi, afektif, dan sosiokultural pemain dengan rancangan pembelajaran aktif (*learning by doing*) (rujukan: Plass, Homer, & Kinzer, 2015; lihat juga `materi_bagian1_sub1.html`).
  2. **Kerangka Kerja MDA & DPE (*Design, Play, Experience*)**: Dekonstruksi game menjadi aturan (*Mechanics*), dinamika (*Dynamics*), dan respons emosional (*Aesthetics/Affect*) serta perluasannya menjadi 4 lapisan inti *serious games* + fondasi teknologi.
  3. **Metodologi Perancangan Alur Permainan Edukatif**: Analisis pemain & tujuan belajar, *Core Gameplay Loop* (mikro/makro & integrasi endogen), pemetaan *Learning Mechanics* ke *Game Mechanics* (LM–GM), serta perancangan progresi kesulitan, *Flow*, *scaffolding*, *graceful failure*, dan skema kontrol.
  4. **Penyusunan *Game Design Document* (GDD)**: Prinsip *living document*, *One-Sheet Game Proposal*, *Ten-Page Design Document* adaptasi edukatif, dan komponen wajib GDD game edukasi.
* **Tugas 1 (Modul 1)**: Draf awal *Game Design Document* (GDD) ringkas: menerapkan templat dengan meniru pola *EcoSort* (C3). Draf dianalisis di Modul 4 (Unit 4.4 bagian 08) dan direvisi menjadi GDD final pada Proyek Akhir Modul 5.
* **Capaian Modul 1 (revisi progresi Bloom, 4 Desember 2026)**: (1) menjelaskan beda game edukatif, GBL, dan gamifikasi (C2); (2) mengidentifikasi unsur MDA dan DPE pada contoh game (C2); (3) menjelaskan prinsip alur dan pengalaman belajar (C2); (4) menerapkan templat GDD ringkas (C3).

---

## Bagian A: Merancang Game Edukatif dengan Kerangka MDA dan DPE

*Sumber utama: **Hunicke, LeBlanc, & Zubek (2004)** tentang MDA Framework dan **Winn (2009)** tentang Design, Play, and Experience (DPE) Framework.*

### 1. Mengapa Kerangka MDA Saja Belum Cukup untuk Merancang Game Edukasi?
* **Fokus Awal MDA Hanya pada Hiburan**: Kerangka kerja MDA (*Mechanics, Dynamics, Aesthetics*) awalnya dirancang dan diajarkan oleh Marc LeBlanc dkk. untuk menganalisis dan merancang game hiburan komersial (*entertainment games*). Fokus utamanya adalah mengoptimalkan kesenangan bermain (*fun factor*).
* **Tantangan Tambahan pada Game Edukasi (*Serious Games*)**: Merancang game edukasi jauh lebih rumit daripada game biasa karena guru tidak hanya mengelola hiburan, tetapi wajib mencapai target instruksional atau capaian belajar (*serious outcomes*) yang terukur.
* **Keterbatasan Kosakata MDA (*Gameplay-Centric*)**: Istilah dalam MDA sangat berpusat pada aturan main (*gameplay-centric*). Ketika perancang mencoba memasukkan unsur pembelajaran, alur cerita, dan antarmuka ke dalam istilah "mekanika-dinamika-estetika", bahasa tersebut menjadi kaku dan menghambat integrasi disiplin ilmu lain seperti pedagogi dan seni bercerita.
* **Perluasan Menjadi DPE**: Oleh karena itu, Brian M. Winn (2009) memperluas MDA menjadi kerangka **DPE (*Design, Play, and Experience*)** untuk menyediakan bahasa bersama, metode analisis, dan proses terstruktur yang menyatukan teori pendidikan, penguasaan materi pelajaran, dan desain permainan ke dalam satu kesatuan utuh.

### 2. Relasi Designer → Design → Play → Experience dan Keterbatasan Kendali Guru
Hubungan antara guru (perancang) dan siswa (pemain) diilustrasikan dalam rantai sebab-akibat berikut:

`Designer --(merancang)--> Design --(dimainkan siswa)--> Play --(menghasilkan)--> Experience (Pemain)`

```
[ GURU / PERANCANG ]
        │
        ▼ (Kendali Langsung Penuh)
   ┌──────────┐
   │  DESIGN  │  (Rancangan: materi, aturan, cerita, tampilan visual/kartu)
   └──────────┘
        │
        ▼ (Dimainkan oleh siswa — Dimediasi karakteristik siswa)
   ┌──────────┐
   │   PLAY   │  (Interaksi aktif, dinamika kelas, pengambilan keputusan)
   └──────────┘
        │
        ▼ (Muncul di benak dan perasaan siswa)
   ┌──────────┐
   │EXPERIENCE│  (Pengalaman belajar, keterlibatan, emosi/afeksi siswa)
   └──────────┘
        │
        └───► [Umpan Balik Iteratif / Playtesting untuk Memperbaiki Design] ───┘
```

#### Prinsip Kunci Keterbatasan Kendali:
1. **Guru Hanya Mengendalikan Lapisan *Design***: Guru hanya memiliki kuasa langsung dalam membuat materi ajar, menetapkan aturan, memilih media/gambar, dan menyusun tantangan. Guru **tidak bisa memaksakan** bagaimana siswa memainkan game tersebut secara persis (*Play*), maupun mendikte emosi dan pengalaman batin apa yang langsung dirasakan siswa (*Experience*).
2. ***Play* adalah Pengalaman yang Dimediasi (*Mediated Experience*)**: Cara siswa memainkan game sangat dipengaruhi oleh latar belakang kognitif, kebiasaan sosial, budaya, dan pengalaman bermain mereka masing-masing. Akibatnya, satu game yang sama dapat menghasilkan pengalaman (*Experience*) yang sangat berbeda pada dua siswa yang berbeda.
3. **Pentingnya Menetapkan *Experience Goals* di Awal**: Karena guru tidak bisa mengontrol hasil akhir secara langsung, perancangan harus dimulai dari menentukan target pengalaman belajar siswa terlebih dahulu (apa yang ingin siswa pahami dan rasakan), kemudian merumuskan rancangannya (*Design*).
4. **Siklus Desain Berulang (*Iterative Process*)**: Keberhasilan game hanya bisa dipastikan melalui uji coba main (*playtesting*) dan evaluasi berkala untuk memperbaiki rancangan aturan secara berulang (*Design → Prototype → Playtest → Iteration back to Design*).

### 3. Tabel 4 Lapisan Inti DPE (*Expanded DPE Framework*)
Berikut adalah rincian empat lapisan utama menurut Winn (2009, hlm. 1013–1015) beserta contoh penerapannya dalam berbagai mata pelajaran di sekolah:

| Nama Lapisan | Elemen *Design* (Apa yang Dibuat Guru) | Elemen *Play* (Apa yang Terjadi Saat Dimainkan) | Elemen *Experience* (Hasil Akhir pada Siswa) | Contoh Penerapan Nyata Lintas Mata Pelajaran |
| :--- | :--- | :--- | :--- | :--- |
| **1. Learning Layer** *(Lapisan Pembelajaran)* | **Konten & Pedagogi**: Standar kompetensi materi pelajaran, konsep ilmiah, dan metode pengajaran (misal: penemuan terbimbing atau latihan bertahap). | **Aktivitas Pengajaran (*Teaching*)**: Proses transfer pengetahuan yang terjadi secara langsung saat siswa menjalankan skenario tugas. | **Capaian Belajar (*Learning*)**: Terjadinya pemahaman konsep baru, retensi ingatan, dan perubahan keterampilan berpikir kritis. | **IPA/Biologi (Rantai Makanan)**: Siswa bermain peran sebagai predator dan mangsa untuk memahami keseimbangan ekosistem tanpa hafalan teks pasif. |
| **2. Storytelling Layer** *(Lapisan Penceritaan)* | **Karakter, Latar, & Narasi**: Dunia fiktif atau historis, profil tokoh yang diperankan, serta pembagian babak alur cerita. | **Aktivitas Bercerita (*Storytelling*)**: Percabangan pilihan keputusan yang diambil siswa yang merajut alur cerita personal mereka. | **Penghayatan Cerita (*Story*)**: Siswa merasakan drama perjalanan tokoh dan memiliki rasa kepemilikan atas kisah yang mereka alami. | **Sejarah/IPS (Peristiwa Rengasdengklok)**: Siswa memilih sudut pandang tokoh pemuda dalam mengambil keputusan diplomasi menjelang proklamasi kemerdekaan. |
| **3. Gameplay Layer** *(Lapisan Permainan)* | **Mekanika (*Mechanics*)**: Aturan formal, giliran bermain, batasan tindakan, kartu tantangan, serta syarat menang/kalah. | **Dinamika (*Dynamics*)**: Pola interaksi nyata di kelas, ketegangan waktu, tawar-menawar antarsiswa, dan strategi giliran. | **Afek (*Affect*)**: Emosi yang bangkit pada diri siswa (rasa penasaran, kepuasan memecahkan masalah, ketegangan kompetisi).* | **Matematika (Pecahan & Desimal)**: Sistem mencocokkan kartu pecahan senilai di mana siswa beradu kecepatan mengombinasikan angka untuk mengklaim wilayah papan. |
| **4. User Experience Layer** *(Lapisan Antarmuka)* | **Tampilan Antarmuka (*User Interface*)**: Tata letak kartu fisik, papan permainan, ukuran huruf, warna simbol, dan kejelasan petunjuk. | **Interaktivitas (*Interactivity*)**: Kemudahan siswa membaca kartu, memindahkan bidak, atau menekan tombol kontrol fisik/layar. | **Keterlibatan (*Engagement*)**: Siswa tenggelam (*immerse*) dalam aktivitas kelas tanpa terbebani kebingungan cara menggunakan alat. | **Bahasa (Kosakata/Tata Bahasa)**: Papan permainan dengan kode warna kategori kata (kata kerja, kata sifat, benda) yang langsung dipahami anak tanpa harus membaca buku petunjuk tebal. |

*\*Catatan Istilah Kunci:* Winn (2009, hlm. 1014) secara sengaja mengubah istilah *"Aesthetics"* dari kerangka MDA menjadi **"Affect"** pada lapisan *Gameplay Layer* DPE. Alasannya, istilah estetika sering disalahartikan sebatas keindahan visual/grafis seni rupa, padahal esensi yang dimaksud adalah respon emosional atau afektif psikologis siswa saat berhadapan dengan aturan main.

### 4. Peran Fondasi *Technology Layer* dan Konsep *"Influence Between Layers"*

#### Peran Fondasi Lapisan Teknologi (*Technology Layer*)
* **Sebagai Landasan Fisik/Digital**: Teknologi berada di lapisan paling bawah diagram DPE sebagai penopang seluruh lapisan lainnya. Perancang game tidak harus menciptakan teknologi baru, tetapi rancangan game diwujudkan di atas media tersebut.
* **Teknologi sebagai Pemungkin Sekaligus Pembatas (*Enabler and Limiter*)**:
  * Pilihan media menentukan apa yang bisa dan tidak bisa dilakukan. Misalnya, game berbasis papan/kartu kertas (*low-tech*) sangat cepat dan murah dibuat untuk menguji pemahaman konsep, tetapi tidak bisa menghadirkan kalkulasi perhitungan angka rumit secara seketika layaknya komputer.
  * Sebaliknya, simulasi komputer memungkinkan visualisasi 3 dimensi dan respons otomatis, namun membutuhkan kesiapan sarana perangkat di sekolah.

#### Konsep Saling Memengaruhi Antarlapisan (*Influence Between Layers*)
Panah vertikal bolak-balik pada kerangka DPE menunjukkan bahwa keputusan pada satu lapisan pasti memicu dampak berantai pada lapisan lainnya:
* **Pedoman Hierarki Resolusi Masalah (Winn, 2009, hlm. 1016)**: Jika terjadi benturan desain antarlapisan, **selesaikan mulai dari lapisan paling atas (*Learning Layer*) ke bawah**. Pada game edukasi, tujuan belajar adalah hal yang paling utama dan paling tidak boleh dikorbankan (*least malleable*), cerita berada di posisi berikutnya, sedangkan aturan main (*gameplay*) dan tampilan antarmuka bersifat paling lentur (*most malleable*) sehingga harus menyesuaikan diri dengan sasaran pembelajaran.

```
     ┌────────────────────────┐
     │  1. LEARNING LAYER     │  ◄── Paling Tidak Boleh Mengalah (Tujuan Utama)
     └──────────┬─────────────┘
                ▼
     ┌────────────────────────┐
     │  2. STORYTELLING LAYER │  ◄── Menyesuaikan Konten Pembelajaran
     └──────────┬─────────────┘
                ▼
     ┌────────────────────────┐
     │  3. GAMEPLAY LAYER     │  ◄── Sangat Lentur (Aturan diubah demi materi)
     └──────────┬─────────────┘
                ▼
     ┌────────────────────────┐
     │  4. USER EXPERIENCE    │  ◄── Sangat Lentur (Tampilan dibuat transparan)
     └──────────┬─────────────┘
                ▼
     ══════════════════════════
        TECHNOLOGY LAYER         ◄── Fondasi Penopang Seluruh Sistem
     ══════════════════════════
```

#### Contoh Kasus Nyata Benturan Antarlapisan:
* **Kasus Pembelajaran Sejarah**: Guru merancang cerita agar siswa dapat mengubah jalannya sejarah kemerdekaan secara bebas (*Storytelling & Gameplay*). Namun, jika perubahan tersebut membuat fakta sejarah menyimpang jauh dari kurikulum inti (*Learning Layer*), guru harus membatasi kebebasan aturan main tersebut agar kebenaran konsep sejarah tetap terjaga.
* **Kasus Antarmuka dan Pemahaman Konsep (Winn, 2009)**: Jika aturan permainan meminta siswa menghitung transaksi yang terlalu rumit pada kartu (*Gameplay*), antarmuka (*User Interface*) akan menjadi penuh sesak dengan angka kecil. Hal ini mengalihkan perhatian siswa dari esensi konsep yang sedang dipelajari menjadi sekadar frustrasi menghitung matematika teknis.

### 5. Kapan Guru Menggunakan Kerangka MDA vs. DPE?
Meskipun saling berkaitan, kedua kerangka kerja ini memiliki skala dan fungsi spesifik yang idealnya digunakan secara berdampingan:

| Parameter | Kerangka MDA (Hunicke dkk., 2004) | Kerangka DPE (Winn, 2009) |
| :--- | :--- | :--- |
| **Cakupan Penggunaan** | **Tingkat Mikro (Fokus pada Aturan Main)**: Digunakan khusus saat membedah, menyeimbangkan, dan menyempurnakan hubungan antara aturan teknis (*Mechanics*), dinamika perilaku siswa (*Dynamics*), dan keseruan emosi (*Aesthetics*). | **Tingkat Makro (Fokus pada Seluruh Proyek Edukasi)**: Digunakan sebagai cetak biru terpadu yang memayungi tujuan kurikulum, skenario cerita, aturan bermain, hingga kesiapan media/fasilitas. |
| **Kapan Digunakan?** | Saat guru menguji coba prototipe dan menemukan masalah teknis di meja kelas (misalnya: permainan terasa membosankan, ada siswa yang terlalu mendominasi, atau waktu giliran terlalu lama). | Sejak awal perencanaan proyek pembelajaran terpadu untuk memastikan materi ajar selaras dengan tema cerita dan media yang tersedia. |
| **Peran Bersamaan** | **MDA bekerja di dalam DPE**: Lapisan *Gameplay Layer* pada DPE sesungguhnya mengadopsi mekanisme logika internal dari kerangka MDA. | **DPE membungkus MDA**: DPE menambahkan dimensi tujuan pedagogi (*Learning Layer*) dan keterbacaan media (*User Experience Layer*) yang tidak dimiliki oleh MDA. |

### Catatan Transparansi Sumber (Bagian A)
* **Poin yang Dibahas Eksplisit dalam Sumber**: Alasan keterbatasan MDA untuk *serious games*; rantai *Designer-Design-Play-Experience* dan keterbatasan kendali perancang; dekonstruksi matriks 4 lapisan DPE dan perubahan istilah *Aesthetics* menjadi *Affect*; peran *Technology Layer* dan hierarki penyelesaian konflik antarlapisan dari atas ke bawah [436–439]; serta dekonstruksi formal mekanika-dinamika-estetika.
* **Poin yang Tidak Dibahas Eksplisit dalam Sumber (Adaptasi Modul Pelatihan Guru)**: Sumber rujukan asli (Winn, 2009 dan Hunicke dkk., 2004) menggunakan contoh studi kasus video game digital perguruan tinggi/industri komersial (seperti *Life Preservers*, *Monopoly*, *Charades*, atau *Quake*). Penyusunan contoh kasus spesifik mata pelajaran sekolah dasar/menengah (Rantai Makanan IPA, Peristiwa Rengasdengklok IPS, dan Pecahan Matematika) pada tabel di atas merupakan bentuk kontekstualisasi materi ajar untuk mempermudah pemahaman guru pemula tanpa mengubah prinsip teoretis sumber aslinya.

---

## Bagian B: Metodologi Perancangan Alur Permainan Edukatif (Analisis Pemain, *Core Gameplay Loop*, Pemetaan LM–GM, & Progresi Tantangan)

*Sumber utama: **George Kalmpourtzis (2018)**, **Jan L. Plass dkk. (2015)**, **Brian M. Winn (2009)**, dan **Wandah Wibawanto**.*

Bagian ini menjabarkan metodologi perancangan game edukatif untuk menjembatani tujuan pembelajaran (*learning objectives*) menjadi alur permainan yang memikat dan terstruktur.

### 1. Analisis Pemain & Tujuan Belajar Sebelum Merancang Game

Dalam perancangan game edukatif, perancang bekerja di dalam **Segitiga Game Edukatif (*Educational Game Triangle*)**, yang menempatkan perancang di tengah relasi dinamis antara **Pemain (*Players*)**, **Game**, dan **Aspek Pembelajaran (*Learning Aspect*)** dalam suatu konteks belajar tertentu (*learning context*).

Sebelum menetapkan aturan atau mekanik, perancang wajib memetakan lima aspek kunci berikut:

* **Karakteristik Usia & Perkembangan Kognitif**:
  Tingkat usia menentukan kapasitas memori kerja (*working memory*), kontrol motorik, dan cara berpikir anak. Anak usia dini dan sekolah dasar lebih mengandalkan representasi visual konkret/ikonik dan manipulasi langsung, sedangkan siswa yang lebih matang telah memiliki kapasitas berpikir sistemik dan penalaran abstrak. Generasi siswa saat ini juga cenderung memiliki gaya belajar eksploratif, menyukai eksperimen daripada instruksi ceramah langsung, serta menuntut respons umpan balik instan.
* **Pengetahuan Awal (*Prior Knowledge*)**:
  Mengetahui apa yang sudah dipahami siswa menjadi fondasi pijakan perancangan. Dampak sebuah pengalaman baru selalu terikat pada pengalaman sebelumnya (*principle of continuity*). Jika pemain sudah akrab dengan genre atau materi tertentu, perancang dapat langsung membangun tantangan di atas skemata tersebut tanpa pengulangan yang membosankan.
* **Kesulitan Belajar & Miskonsepsi Spesifik**:
  Hal yang paling krusial bukan sekadar apa yang belum diketahui siswa, melainkan **apa yang siswa kira mereka tahu tetapi sebenarnya keliru (miskonsepsi)**. Game edukasi yang efektif tidak dirancang untuk sekadar menyajikan daftar fakta hafalan, melainkan menjadi alat untuk mengubah intuisi dan merestrukturisasi pemahaman sistemik siswa terhadap materi. Mengidentifikasi miskonsepsi umum memungkinkan perancang membuat tantangan yang secara sengaja menguji dan membenahi cara berpikir siswa.
* **Konteks Penggunaan di Kelas (*Didactical Situation*)**:
  Game tidak dimainkan di ruang hampa, melainkan di dalam situasi didaktis tertentu (formal, non-formal, mandiri, atau kelompok). Skenario pembelajaran umumnya terbagi menjadi tiga fase: **Fase Pengenalan (*Introduction*)**, **Fase Aktivitas (*Activity/Gameplay*)**, dan **Fase Refleksi (*Debriefing*)**. Konteks kelas menuntut alur durasi yang jelas (misalnya sesi mikro 5–15 menit), kemudahan akses perangkat, serta peran guru sebagai fasilitator yang mengontekstualisasikan temuan bermain ke dalam kurikulum.
* **Indikator Keberhasilan Belajar yang Terukur (*Measurable Objectives*)**:
  Perancang harus membedakan antara tujuan umum pembelajaran (*learning aims*) dengan tujuan instruksional khusus (*learning objectives*). Tujuan instruksional wajib dirumuskan secara terukur (*measurable*) dan berorientasi pada tindakan siswa (*player-oriented*) menggunakan taksonomi pendidikan seperti Taksonomi Bloom (misal: membedakan, menghitung, menganalisis, mengevaluasi). Keterukuran ini yang menjadi dasar penentuan kondisi menang (*winning conditions*) dan sistem evaluasi di dalam game.

### 2. *Core Gameplay Loop*: Definisi, Tingkatan, dan Integrasi Endogen

#### A. Definisi *Core Gameplay Loop*
Secara teoretis, siklus permainan (*game loop*) dalam pembelajaran berbasis game merupakan model dasar berulang yang terdiri dari tiga komponen utama: **Tantangan (*Challenge*) → Tindakan/Respon (*Response*) → Umpan Balik Sistem (*Feedback*)** di dalam lingkungan bermain (*magic circle*). Lingkaran ini tercipta saat umpan balik yang diterima siswa menjadi tantangan baru atau mendorong siswa memperbarui respon strateginya.

#### B. Perbedaan Mikro-Loop dan Makro-Loop
Alur permainan terstruktur memisahkan siklus bermain menjadi dua lapisan:
* **Mikro-Loop (Detik hingga Menit)**:
  Tindakan mekanis instan yang dilakukan pemain berulang-ulang dalam hitungan detik. Misalnya: mengarahkan kursor, melompat, menyeret kartu ke wadah klasifikasi, atau mengetik angka jawaban. Di sinilah interaksi kognitif dan motorik langsung terjadi.
* **Makro-Loop (Sesi hingga Jam)**:
  Progresi struktural jangka panjang yang dicapai pemain setelah menyelesaikan serangkaian mikro-loop. Misalnya: akumulasi poin untuk membuka babak/level baru, mengumpulkan komponen untuk membangun ekosistem lengkap, menyelesaikan satu peta materi sejarah, atau meraih lencana kompetensi (*badges*).

#### C. Langkah Merumuskan *Core Gameplay Loop* Terintegrasi (Endogen / Intrinsik)
Perancang game edukatif harus menghindari **Sindrom Sayur Berlapis Cokelat (*Chocolate-Coated Cabbage Syndrome*)**, yaitu kondisi saat materi pelajaran hanya dijadikan jeda membaca teks tanpa interaktivitas dan tidak menyatu dengan mekanik bermainnya. Integrasi yang ideal adalah **Game Edukatif Endogen (*Endogenous Learning Game*)**, di mana mekanika bermain itu sendiri yang mengejawantahkan materi pelajaran (*learning content embodies the gameplay*).

Langkah konkret merumuskannya:
1. **Dekomposisi Pengetahuan Menjadi Sistem Aturan (*Systems-Based Approach*)**:
   Ubah materi ajar dari sekadar teks statis menjadi sistem aturan interaktif yang memiliki sebab-akibat. Jika mengajarkan pecahan matematika, jadikan pecahan sebagai sifat fisik objek di mana balok dapat dipotong dan digabungkan (*Slice Fractions*); jika mengajarkan sintaks kalimat, jadikan kata sebagai balok konstruksi yang membuka jalan.
2. **Kaitkan Aksi Pemain Langsung dengan Operasi Kognitif**:
   Tindakan fisik yang dilakukan pemain di mikro-loop harus mencerminkan operasi mental yang ingin dilatih. Aksi memotong es melatih konsep pembagian; aksi menyeimbangkan timbangan melatih persamaan aljabar.
3. **Umpan Balik Kausalitas Alami (*Inherent Causality*)**:
   Konsekuensi di dalam game harus muncul secara logis dari sifat materi tersebut. Jika pemain salah mengombinasikan bahan kimia, reaksinya meledak atau tidak terjadi perubahan warna, bukan sekadar layar bertuliskan "Jawaban Salah".

### 3. Pemetaan Aktivitas Belajar ke Mekanik Permainan (*Learning Mechanics to Game Mechanics*)

Jan L. Plass dkk. merumuskan bahwa **Mekanika Pembelajaran (*Learning Mechanics / LM*)** adalah tindakan interaktif yang memfasilitasi proses belajar, sedangkan **Mekanika Penilaian (*Assessment Mechanics / AM*)** adalah tindakan yang dirancang untuk mengukur penguasaan materi. Keduanya harus selaras dengan **Mekanika Permainan (*Game Mechanics / GM*)**.

Berikut adalah tabel matriks pemetaan 6 pola mekanik umum lintas mata pelajaran:

| Pola Mekanik | Aktivitas Belajar (*Learning Mechanics*) | Mekanik Permainan (*Game Mechanics*) | Contoh Skenario & Konsep Materi | Umpan Balik Edukatif (*Educational Feedback*) | Bukti Pencapaian Belajar (*Assessment Mechanics*) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Mengklasifikasi (*Classifying*)** | Memilah dan mengelompokkan elemen berdasarkan atribut atau kriteria esensial. | *Drag and drop*, menyortir objek bergerak ke zona penampung (*sorting bin*). | **IPA / Ekologi**: Memilah aneka limbah ke dalam wadah Organik vs. Anorganik. | Objek memantul keluar dengan pesan sifat degradasi material jika salah wadah. | Tingkat akurasi pemilahan ≥ 85% tanpa bantuan visual petunjuk. |
| **2. Mengurutkan (*Sequencing*)** | Menyusun tahapan kronologis, algoritma prosedural, atau hierarki nilai. | *Path-building*, menghubungkan simpul jalur, meletakkan kartu bertingkat. | **Sejarah / Bahasa**: Menyusun kronologi peristiwa Rengasdengklok atau urutan kalimat naratif. | Garis waktu terkunci dan beranimasi runtut jika urutan peristiwa logis dan valid. | Keberhasilan menyusun rantai sebab-akibat dengan jumlah langkah minimal. |
| **3. Memasangkan (*Matching / Pairing*)** | Menemukan relasi analogi, pasangan nilai ekuivalen, atau definisi konsep. | *Tile-matching*, membalik kartu memori, penarikan garis relasi. | **Matematika / Seni**: Memasangkan simbol notasi musik dengan ketukan, atau pecahan biasa dengan desimal. | Kartu menyatu dan mengeluarkan harmoni suara nada yang tepat jika nilai cocok. | Menuntaskan seluruh pasangan dalam batas waktu dan tanpa salah coba acak. |
| **4. Memecahkan Teka-Teki (*Puzzle Solving*)** | Menganalisis keterbatasan sumber daya dan merumuskan strategi deduksi logis. | Manipulasi bentuk spasial, memotong balok, menempatkan beban pemberat. | **Fisika / Matematika**: Memotong balok es untuk memadamkan lava rintangan jalan mamut (*Slice Fractions*). | Es mencairkan lava secara proporsional sesuai volume potongan pecahan es. | Kemampuan memecahkan teka-teki pecahan tanpa pemicu tombol bantuan (*hints*). |
| **5. Simulasi Sebab-Akibat (*Simulation*)** | Memanipulasi variabel sistem untuk mengamati dampak perubahan kondisi secara dinamis. | *Parameter sliders*, saklar on/off, penempatan elemen lingkungan. | **Ekonomi / Geografi**: Mengatur tingkat suku bunga dan pajak untuk mengontrol laju inflasi kota. | Grafik indikator kesejahteraan masyarakat dan harga pasar berfluktuasi secara langsung. | Siswa mampu menjaga kestabilan ekonomi simulasi selama minimal 5 siklus waktu. |
| **6. Pengambilan Keputusan (*Role-Playing / Dilemma*)** | Mengevaluasi sudut pandang, menimbang etika moral, dan memprediksi risiko. | Dialog bercabang (*branching choice*), alokasi sumber daya darurat. | **Sosiologi / Kesehatan**: Berperan sebagai relawan yang memutuskan prioritas logistik medis saat wabah. | Reaksi respon dialog emosional dari karakter non-pemain (*NPC*) dan perubahan status wilayah. | Riwayat rekaman keputusan (*log data*) menunjukkan pertimbangan prinsip keadilan sosial. |

### 4. Perancangan Struktur Level, Progresi Kesulitan, & Skema Kontrol

#### A. Menjaga Kondisi Aliran (*Flow State*)
Mihaly Csikszentmihalyi mengemukakan bahwa kondisi *Flow* terjadi saat seseorang tenggelam secara optimal dalam suatu aktivitas yang memicu konsentrasi dan kepuasan intrinsik. Dalam game edukasi, tantangan (*challenges*) yang disajikan harus berimbang dengan kapasitas keterampilan (*skills*) pemain:
* Jika tantangan **terlalu tinggi** di atas keterampilan siswa, akan memicu kecemasan (*anxiety*) dan keputusasaan hingga siswa berhenti bermain.
* Jika tantangan **terlalu rendah**, siswa akan merasa bosan (*boredom*) dan kehilangan motivasi.
* Saluran Aliran (*Flow Channel*) bukanlah garis lurus kaku, melainkan rentang penyesuaian dinamis yang terus bergerak naik seiring meningkatnya kemahiran siswa. Game edukatif juga menerapkan *Hukum Yerkes-Dodson*, di mana sedikit ketegangan/arousal yang terukur justru meningkatkan efisiensi kinerja kognitif, asalkan tidak melampaui ambang stres berlebihan.

#### B. Penataan Progresi Kesulitan & *Pacing*
Brian M. Winn dan George Kalmpourtzis menggarisbawahi prinsip penataan kurva belajar (*learning curve*):
1. **Pembatasan Pilihan di Awal (*Limiting Choices*)**:
   Pada awal permainan, pemain tidak boleh dibebani terlalu banyak mekanisme atau tombol. Berikan pilihan sederhana, lalu tambahkan opsi tindakan baru secara bertahap seiring terbukanya tujuan baru.
2. **Frekuensi Imbalan pada Titik Terjal (*Reward Frequency*)**:
   Pada bagian kurva belajar yang paling menanjak (saat materi ajar paling sulit dipahami), berikan penguatan positif (*reinforcements/rewards*) lebih sering untuk menjaga persistensi usaha siswa.
3. **Pemberian Jeda Istirahat (*Pacing*)**:
   Rancang pergantian ritme antara momen-momen tantangan intensif yang menguras konsentrasi kognitif dengan momen relaksasi atau eksplorasi bebas agar siswa tidak mengalami kelelahan mental (*cognitive overload*).

#### C. *Scaffolding* Bertahap & *Fading*
Mekanisme perancah (*scaffolding*) mengacu pada konsep *Zone of Proximal Development* (ZPD) Vygotsky, di mana sistem memberikan bantuan terarah saat siswa belum mampu mandiri, lalu perlahan menarik bantuan tersebut (*fading*) saat siswa mulai menguasai konsep:
* **Tingkat 1 (Level Pengenalan / Tutorial)**: Sistem menyediakan tutorial eksplisit, panduan visual, serta pembatasan ruang kesalahan untuk memperkenalkan aturan dasar.
* **Tingkat 2 (Praktik Terbimbing / *Adaptive Hints*)**: Siswa mencoba menyelesaikan tantangan mandiri. Jika siswa mengalami kebuntuan, sistem menyajikan petunjuk konseptual adaptif (*just-in-time feedback*).
* **Tingkat 3 (Kemandirian Penuh / *Fading*)**: Bantuan ditiadakan secara total; siswa diuji melalui rintangan yang mengintegrasikan beberapa sub-keterampilan sekaligus.

#### D. Prinsip Kegagalan yang Menyenangkan (*Graceful Failure*)
Dalam game edukasi, kekalahan atau kegagalan bukanlah hukuman terminal (*game over* yang mematikan motivasi), melainkan **bagian alami dan esensial dari proses belajar** (*productive failure*).

Prinsip *graceful failure* diwujudkan melalui:
* **Penurunan Konsekuensi Negatif**: Memberikan kesempatan mencoba kembali secara instan (*retry*) tanpa menghapus total kemajuan yang sudah diraih.
* **Kebebasan Eksplorasi (*Freedom to Fail*)**: Siswa berani mengambil risiko dan menguji hipotesis yang tidak lazim karena lingkungan bermain memberikan rasa aman dari sanksi nilai akademik.
* **Umpan Balik Korektif yang Menjelaskan Sebab**: Saat siswa gagal, sistem menyajikan umpan balik informatif yang menjelaskan *mengapa* tindakan tersebut keliru dan memberikan panduan refleksi untuk menyusun strategi baru pada percobaan berikutnya.

#### E. Skema Kontrol yang Mereduksi Beban Kognitif Luar
Antarmuka dan skema kendali harus dibuat **transparan dan intuitif** (*self-descriptive*). Sesuai *Cognitive Load Theory*, energi mental siswa harus tercurah sepenuhnya untuk memproses materi pelajaran (*germane/generative cognitive load*), bukan terbuang sia-sia karena bingung mengoperasikan tombol navigasi (*extraneous cognitive load*). Kendali yang sederhana (seperti sentuhan tunggal atau seret-lepas) memungkinkan siswa fokus penuh pada pemecahan masalah kognitifnya.

---

## Bagian C: Dokumentasi Desain Game Edukatif (*Game Design Document*)

*Sumber utama: **Scott Rogers (2010)**, **George Kalmpourtzis (2018)**, **Brian M. Winn (2009)**, dan **Jan L. Plass dkk. (2015)**.*

Dokumentasi desain game berfungsi sebagai jembatan komunikasi antara gagasan pedagogis guru dengan eksekusi teknis tim produksi (seniman visual, pengembang logika, dan evaluator pembelajaran).

### 1. Prinsip GDD sebagai *"Living Document"* (Dokumen Hidup)

#### Hakikat Dokumen Hidup
Scott Rogers menekankan bahwa GDD adalah **entitas hidup (*living thing*)**; seluruh isi di dalamnya bersifat **cair (*liquid*)** dan senantiasa berubah mengikuti batasan teknologi, temuan saat uji coba bermain (*playtesting*), maupun realitas waktu produksi. GDD bukanlah naskah perjanjian hukum yang kaku, melainkan alat kerja kolaboratif yang terus dimutakhirkan.

#### Ciri-Ciri GDD yang Efektif
Menurut Kalmpourtzis dan Rogers, dokumen desain yang fungsional memiliki karakteristik utama:
1. **Sederhana (*Simple Structure*)**: Struktur dokumen tidak berbelit-belit sehingga pembaca tidak tersesat dalam referensi silang yang membingungkan.
2. **Jelas dan Ringkas (*Clear & To the Point*)**: Menjelaskan konsep secara lugas dan terarah tanpa jargon teknis yang tidak perlu. Rogers menyarankan bahwa menuliskan status *"TBD"* (*To Be Determined*) jauh lebih baik daripada memaksakan rincian spekulatif yang belum matang.
3. **Komunikatif dan Deskriptif (*Communicative & Descriptive*)**: Menggunakan bantuan visual seperti sketsa kasar, diagram alur, *storyboard*, atau tabel untuk menjelaskan aturan dan nuansa permainan secara konkret.
4. **Mudah Direvisi (*Adaptable*)**: Format dokumen (baik dokumen teks, sistem *wiki*, maupun papan kolaborasi) mudah diperbarui setiap kali terjadi iterasi desain.

#### Kesalahan Umum Perancang Pemula
* **Sindrom Dokumen Tebal (*The "Doorstop" Syndrome*)**: Kesalahan paling fatal dari pembuat game pemula adalah menyusun dokumen beratus-ratus halaman yang sangat padat dan tebal. Dokumen semacam ini menjadi tidak berguna karena anggota tim produksi tidak akan membacanya dan justru merasa kewalahan.
* **Formalitas yang Menghambat Aksi**: Berfokus berlebihan pada format baku birokratis sehingga kehilangan fokus utama, yaitu melahirkan pengalaman bermain yang menyenangkan dan bermakna.
* **Keengganan Mengubah Dokumen**: Menganggap apa yang tertulis pertama kali di GDD sudah mutlak, sehingga menolak masukan dari hasil uji coba main siswa (*playtest*).

### 2. Anatomi Lengkap *"One-Sheet Game Proposal"*

*One-Sheet Game Proposal* adalah dokumen ikhtisar konsep setebal **satu halaman** yang bertujuan menyelaraskan visi seluruh tim agar berada di "halaman yang sama" (*on the same page*), sekaligus menjadi alat presentasi singkat (*pitching tool*) yang memikat bagi pemangku kepentingan (seperti kepala sekolah, kurator, atau penyandang dana).

#### Komponen Wajib *One-Sheet* (Rogers, 2010):
1. **Judul Game (*Game Title*) & Gambar Pemikat**: Nama proyek yang menarik disertai ilustrasi konsep atau logo yang mencerminkan tema.
2. **Platform Sasaran (*Target Platform*)**: Media permainan yang dituju (misalnya: *Web Browser/HTML5*, gawai *Android*, atau *Board Game* fisik).
3. **Sasaran Pengguna & Usia (*Target Audience / Age*)**: Rentang umur peserta didik dan karakteristik target sasaran (misal: Siswa SMP Usia 12–15 tahun).
4. **Peringkat Kelayakan Usia (*Target Rating*)**: Standar kesesuaian konten (misalnya: *Early Childhood* atau *Everyone*).
5. **Ringkasan Game (*Game Summary / Elevator Pitch*)**: Deskripsi narasi singkat yang merangkum awal, tengah, dan akhir cerita, tujuan utama pemain, serta gaya bermain yang dikemas secara padat dan manis.
6. **Bagan Alur Permainan (*Game Outline*)**: Rincian siklus babak atau alur aktivitas inti pemain (*core gameplay loop*) secara lebih mendalam daripada ringkasan, tanpa terjebak ke detail teknis mikro.
7. **Poin Keunggulan Unik (*Unique Selling Points / USP*)**: Berisi 5–7 butir fitur paling menonjol yang membedakan game ini dari produk lain (misal: gaya bermain, integrasi kuis adaptif, mode kooperatif).
8. **Produk Pembanding Serupa (*Similar Competitive Products / Comps*)**: Menyebutkan 2–3 judul game lain yang sudah dikenal luas sebagai pembanding mekanika atau suasana.

#### Panduan Menulis *Elevator Pitch* yang Tajam
*Elevator pitch* harus mampu menjelaskan esensi permainan dan memikat pendengar dalam waktu kurang dari 30 detik. Rogers mencontohkan formula komparasi sederhana: **"X bertemu Y" (*X meets Y*)**.
* *Contoh Komersial Rogers*: *"Farmville meets Tower Defense meets MechWarrior"*.
* *Contoh Edukatif*: *"Monopoli perdagangan bertemu simulasi bursa saham untuk belajar literasi finansial remaja."*

### 3. Bedah Rinci *"Ten-Page Design Document"* (Rogers, 2010) dan Adaptasinya untuk Game Edukatif

Dokumen 10 halaman (*Ten-Page Document*) berfungsi sebagai panduan sepuluh topik utama (*ten-pointer*) yang menjabarkan rancangan secara proporsional sebelum masuk ke tahap produksi. Berikut fungsi asli tiap halaman menurut Rogers serta adaptasinya untuk konteks pembelajaran:

| Halaman | Fokus Asli (Scott Rogers, 2010) | Adaptasi untuk Game Edukatif & Desain Instruksional |
| :---: | :--- | :--- |
| **1** | **Halaman Judul (*Title Page*)**: Judul/logo, kontak perancang, platform, target audiens, rating usia, dan jadwal rilis. | **Identitas Pembelajaran**: Ditambahkan mata pelajaran/topik ajar spesifik dan konteks implementasi kelas (intrakurikuler, ekstrakurikuler, atau tugas mandiri). |
| **2** | **Cerita dan Gaya Bermain (*Story & Gameplay*)**: Paragraf alur cerita (awal, tengah, resolusi) dan tahapan alur bermain. | **Konteks Narasi Edukatif**: Mengaitkan cerita fiktif/historis dengan skenario masalah dunia nyata yang memicu keingintahuan siswa. |
| **3** | **Alur Permainan (*Game Flow*)**: Cara pemain berkembang seiring meningkatnya tantangan (XP, skor, kemampuan baru). | **Progresi Kompetensi Belajar**: Penjenjangan tantangan berdasarkan *Zone of Proximal Development* (ZPD) dan kemandirian kognitif siswa. |
| **4** | **Karakter dan Kontrol (*Character & Controls*)**: Profil tokoh yang dimainkan dan pemetaan tombol kontrol fisik/layar. | **Peran Siswa & Skema Interaksi**: Peran aktif siswa dalam simulasi dan kesederhanaan kendali agar tidak menimbulkan beban kognitif luar (*extraneous cognitive load*). |
| **5** | **Konsep Gameplay Utama & Fitur Perangkat**: Genre game, pembagian babak/level, dan pemanfaatan perangkat keras. | **Aktivitas Belajar Inti (*Learning Tasks*)**: Jenis tugas eksplorasi (misal: klasifikasi, pemecahan teka-teki logika) dan penyesuaian media gawai siswa. |
| **6** | **Dunia Permainan (*Game World*)**: Lingkungan yang dikunjungi, suasana (*mood*), dan diagram alur navigasi peta level. | **Konteks Situasi Belajar (*Situated Context*)**: Tata ruang lingkungan visual yang relevan dengan konsep materi ajar (misal: laboratorium maya, ekosistem hutan). |
| **7** | **Antarmuka (*Interface*)**: Struktur menu, navigasi layar utama, dan diagram alur layar (*UI screen flow*). | **Desain Antarmuka Edukatif**: Kejelasan visual kartu soal, transparansi indikator skor/waktu, dan kemudahan navigasi siswa. |
| **8** | **Mekanika & Item Penguat (*Mechanics & Power-ups*)**: Aturan interaksi lingkungan dan barang koleksi penguntung pemain. | **Mekanika Belajar & Bantuan (*Scaffolding*)**: Transformasi *Power-ups* menjadi petunjuk (*hints*), kartu rumus, atau kamus istilah untuk membantu siswa yang kesulitan. |
| **9** | **Musuh dan Bos (*Enemies & Bosses*)**: Rintangan lawan berkala, variasi serangan musuh, dan tantangan penutup level. | **Tantangan Belajar & Rintangan Miskonsepsi**: Transformasi *Enemies* menjadi soal jebakan/miskonsepsi umum siswa, dan *Bosses* menjadi tugas unjuk kerja integratif bab. |
| **10** | **Adegan Selingan, Bonus, & Pembanding**: Animasi pembuka/penutup (*cutscenes*), materi yang dapat dibuka, dan kompetitor. | **Refleksi Pasca-Main (*Debriefing*) & Bukti Belajar**: Video pengantar konsep materi, sertifikat capaian, lembar diskusi kelas, dan kuis akhir. |

### 4. Komponen Tambahan yang Wajib Ada pada GDD Game Edukatif

Game edukasi berbeda secara fundamental dari game komersial biasa karena memiliki tanggung jawab instruksional. Oleh karena itu, GDD game edukasi wajib memuat empat komponen tambahan berikut:

#### A. Tujuan dan Capaian Pembelajaran (*Learning Aims & Objectives*)
* **Tujuan Umum (*Learning Aim*)**: Pernyataan umum mengenai kompetensi payung yang hendak dibangun melalui permainan.
* **Tujuan Khusus (*Learning Objectives*)**: Penjabaran terukur mengenai perilaku kognitif, afektif, atau psikomotorik spesifik yang diharapkan dicapai siswa. Kalmpourtzis dan Winn menekankan bahwa tujuan ini harus dirumuskan secara terukur menggunakan taksonomi pendidikan (seperti Taksonomi Bloom: *mengingat, memahami, menerapkan, menganalisis, mengevaluasi*).

#### B. Matriks Pemetaan Mekanika ke Tujuan Belajar (*Learning & Assessment Mechanics Mapping*)
Jan L. Plass dkk. (2015) menekankan bahwa mekanika game edukasi harus dirancang secara sengaja untuk mencerminkan proses belajar. Perancang harus menyusun matriks pemetaan:
* **Mekanika Pembelajaran (*Learning Mechanics*)**: Tindakan bermain yang secara langsung melatih konsep sasaran (misal: tindakan memotong balok es untuk memahami konsep pembagian pecahan pada game *Slice Fractions*).
* **Mekanika Penilaian (*Assessment Mechanics*)**: Tindakan pemain yang sengaja dirancang untuk merekam dan menguji sejauh mana siswa menguasai kompetensi tertentu di tengah permainan.

#### C. Diagram Alur Permainan dan Antarmuka (*Game Flowchart*)
GDD wajib menyertakan diagram alur visual yang memperlihatkan transisi layar dari awal hingga akhir:

`Halaman Judul → Pengenalan Skenario/Cerita → Aktivitas Belajar Inti (Siklus Tantangan) → Evaluasi/Kuis → Layar Hasil & Refleksi`

Diagram alur ini memastikan siklus bermain (*game cycle*) berjalan selaras dengan siklus pembelajaran: adanya tantangan (*challenge*), tindakan respon siswa (*response*), dan umpan balik sistem (*feedback*) yang berkelanjutan.

#### D. Bukti Pencapaian Belajar (*Evidence of Learning & Assessment*)
Bagian ini mendokumentasikan bagaimana guru mengetahui bahwa siswa benar-benar belajar:
* **Penilaian Terselubung (*Stealth / Dynamic Assessment*)**: Pengumpulan data proses bermain secara otomatis (seperti jumlah percobaan, kecepatan merespons, dan pola kesalahan siswa) tanpa menginterupsi keseruan bermain.
* **Umpan Balik Formatif & Refleksi (*Debriefing*)**: Penyediaan sesi perenungan terpandu setelah bermain agar pengetahuan yang didapatkan selama bermain dapat ditransformasikan menjadi pemahaman konseptual yang utuh.

### Catatan Transparansi Sumber (Bagian C)
* **Berdasarkan Sumber**: Konsep GDD sebagai *living document*, template *One-Sheet* (komponen, *elevator pitch* "X meets Y", comps), dan struktur *Ten-Page Document* (halaman 1–10) merujuk langsung pada Rogers (2010). Sifat GDD yang sederhana, jelas, komunikatif, serta bahaya dokumen tebal merujuk pada Kalmpourtzis (2018, Bab 14). Komponen tujuan belajar terukur, taksonomi Bloom, pemetaan *learning mechanics*, dan *stealth assessment* merujuk pada Winn (2009), Kalmpourtzis (2018), dan Plass dkk. (2015).
* **Adaptasi Kontekstual**: Padanan istilah pada tabel adaptasi 10 halaman (misalnya mengubah *Enemies* menjadi *Rintangan Miskonsepsi* dan *Power-ups* menjadi *Bantuan/Scaffolding*) merupakan adaptasi pedagogis analitis yang menjembatani struktur buku Rogers ke dalam prinsip instruksional sumber-sumber game edukasi.

---

## Bagian D: Penerapan Studi Kasus Modul 1 — *"EcoSort: Game Pilah Sampah"*

*Catatan: Proyek "EcoSort" adalah contoh berkesinambungan untuk Modul 1–5 yang diselesaikan peserta selama 1 siklus penuh sebagai latihan sebelum merancang proyek akhir mandiri. Rancangan konseptual dan pedagogis lengkap berikut disintesis berdasarkan kerangka Game-Based Learning, MDA, DPE, serta metodologi Game Design Document (GDD).*

* **Target Pembelajaran**: Siswa memahami klasifikasi jenis sampah (Organik dan Anorganik) serta melatih ketangkasan kognitif melalui interaksi langsung (*learning by doing*) (Plass dkk., 2015).
* **Premis Game**: Pemain membantu maskot mengumpulkan dan memilah sampah yang berjatuhan ke tempat sampah yang sesuai sebelum waktu habis atau nyawa berkurang.

### 1. Draf Lengkap *One-Sheet Game Proposal* (Format Scott Rogers)

```text
================================================================================
                              ECOSORT 2D: GAME PILAH SAMPAH
                              (Concept Overview / One-Sheet)
================================================================================
Platform Sasaran : Web Browser (HTML5) & Perangkat Bergerak Android
Target Audiens   : Siswa Sekolah Dasar (Usia 7–12 Tahun)
Peringkat Usia   : Everyone (E) / Semua Umur
--------------------------------------------------------------------------------
GAME SUMMARY (RINGKASAN GAME & ELEVATOR PITCH)
Taman Kota Hijau terancam tertimbun limbah akibat kebiasaan warga yang membuang 
sampah sembarangan! Pemain berperan sebagai "Kiko", sang Jagawana Cilik, yang 
bertugas menyelamatkan ekosistem taman dengan menyortir aneka benda sampah yang 
jatuh dari langit ke wadah yang tepat: Tong Hijau untuk Organik dan Tong Kuning 
untuk Anorganik. Kecepatan dan ketepatan adalah kunci; pemilahan yang tepat 
memberikan poin konservasi (+10), sedangkan kesalahan pemilahan mengurangi 
stamina/nyawa (-1) sembari memunculkan fakta sains mengapa benda tersebut salah 
tempat. Pemain menang jika berhasil menjaga kebersihan taman hingga gelombang 
sampah berakhir dan memperoleh lencana "Pahlawan Ekologi".

ELEVATOR PITCH (Formula Scott Rogers: X meets Y):
"Fruit Ninja bertemu Pemilahan Sampah Nyata; pemain melatih ketangkasan motorik 
dan daya pilah kognitif untuk menyelamatkan lingkungan secara langsung!"
--------------------------------------------------------------------------------
GAME OUTLINE (BAGAN ALUR PERMAINAN)
Permainan terbagi ke dalam 3 babak terstruktur yang mencerminkan siklus belajar:
1. Babak Persiapan (Preparation/Tutorial): Pengenalan sifat pembusukan material 
   dan identifikasi kode warna tong sampah.
2. Babak Inti (Sorting Waves): Objek sampah berjatuhan dengan variasi kecepatan; 
   pemain menyeret objek ke tong yang sesuai. Terjadi siklus evaluasi instan 
   (Challenge -> Response -> Feedback) pada setiap objek.
3. Babak Evaluasi & Refleksi (Debriefing): Rangkuman persentase akurasi, kartu 
   koleksi material daur ulang yang berhasil diselamatkan, serta kuis refleksi 
   dampak limbah terhadap lingkungan hidup.
--------------------------------------------------------------------------------
UNIQUE SELLING POINTS (5 USP EDUKATIF)
1. Endogenous Learning Mechanics: Aksi bermain (menyeret ke wadah) adalah esensi 
   dari kompetensi yang dipelajari (klasifikasi taksonomi sampah), bukan kuis teks 
   yang ditempelkan secara terpisah (menghindari "chocolate-coated cabbage").
2. Graceful Failure & Scaffolding: Kesalahan memilah tidak langsung mematikan 
   permainan, melainkan memicu umpan balik formatif instan mengenai sifat material 
   dan memberikan kesempatan pemulihan strategi.
3. Dual-Control Accessibility: Optimal untuk layar sentuh tablet/ponsel (drag-and-
   drop langsung) maupun peramban komputer sekolah (klik-dan-geser mouse).
4. Stealth Assessment & Activity Logs: Merekam data kebingungan kognitif siswa 
   (objek mana yang paling sering salah dipilah) tanpa menginterupsi keseruan.
5. Contextual Ecological Storytelling: Setiap sampah yang berhasil dipilah 
   mengubah latar visual taman dari kumuh-gersang menjadi asri dan berbunga.
--------------------------------------------------------------------------------
PRODUK PEMBANDING SERUPA (SIMILAR COMPETITIVE PRODUCTS / COMPS)
• Toca Life: Plants & Nature (Eksplorasi ramah anak dengan gaya visual ceria).
• Slice Fractions (Kerapian integrasi mekanika fisik dengan konsep belajar murni).
• Recycle Hero / Garbage Gobblers (Game bertema serupa, namun EcoSort unggul pada 
  sistem perancah kognitif dan umpan balik sifat degradasi material).
================================================================================
```

### 2. Ringkasan Adaptasi Komponen *Ten-Page Design Document* untuk EcoSort

Rancangan 10 poin ini mengadaptasi struktur asli Scott Rogers ke dalam kebutuhan pedagogis:

#### A. *Core Gameplay Loop* (Mikro & Makro)
* **Mikro-Loop (Hitungan Detik)**:
  1. **Tantangan (*Challenge*)**: Objek sampah (misal: kulit pisang) muncul dari atas layar dan meluncur turun.
  2. **Tindakan (*Response*)**: Siswa mengamati atribut visual objek, mengidentifikasi sifat materialnya di memori kerja, lalu menyeretnya (*drag-and-drop*) ke Tong Hijau.
  3. **Umpan Balik (*Feedback*)**: Tong melahap sampah dengan efek bunyi ceria ("Clink!"), skor bertambah `+10`, dan indikator kebersihan taman meningkat.
* **Makro-Loop (Sesi Bermain 5–10 Menit)**:
  Siswa menyelesaikan satu gelombang (*wave*) → Menghadapi jenis material baru yang lebih menantang → Mempertahankan nyawa → Menyelesaikan level → Membuka kartu ensiklopedia sains → Memasuki sesi refleksi kelas (*debriefing*).

#### B. Progresi 3 Level Kesulitan (*Difficulty Curve & Pacing*)
Sesuai kurva belajar dan *Zone of Proximal Development* (ZPD), kesulitan bertambah seiring peningkatan kemahiran siswa:
* **Level 1: Sampah Rumah Tangga Dasar (Pengenalan Konkret)**
  * *Materi*: Sampah dengan ciri visual sangat kontras (Organik: apel digigit, daun kering; Anorganik: botol plastik transparan, kaleng soda).
  * *Pacing*: Kecepatan jatuh lambat, jeda antar-objek 3 detik. Bantuan visual aktif (tong berkedip lembut memberi petunjuk warna).
* **Level 2: Sampah Sekolah & Kertas (Tantangan Distraktor/Miskonsepsi)**
  * *Materi*: Memperkenalkan objek yang sering memicu miskonsepsi, seperti **kertas, kardus, dan stik es krim kayu** (banyak anak mengira kertas adalah anorganik karena buatan pabrik, padahal organik/mudah terurai).
  * *Pacing*: Kecepatan sedang, muncul 2 objek bersamaan. Bantuan visual ditarik (*fading*).
* **Level 3: Sampah Residu & Bahan Campuran (Pengujian Integratif)**
  * *Materi*: Benda komposit/anorganik sulit terurai (baterai bekas, kantong kresek, styrofoam, pecahan kaca).
  * *Pacing*: Ritme dinamis (cepat lalu melambat untuk memberi jeda kognitif), menuntut klasifikasi cepat dan presisi tinggi.

#### C. Skema Kontrol (*Player Controls*)
* **Mekanisme Utama**: *Single Touch / Click, Hold, and Drag*.
* **Ergonomi Kognitif**: Menghindari kombinasi tombol rumit agar seluruh kapasitas mental siswa tercurah pada identifikasi jenis sampah (*germane cognitive load*), bukan pada pengoperasian antarmuka (*extraneous cognitive load*). Objek memiliki area sentuh (*hitbox*) yang toleran terhadap jari anak-anak.

#### D. Mekanik & Tantangan (*Mechanics & Enemies/Bosses Adaptation*)
* **Mekanik Inti**: Gravitasi sampah, deteksi area tabrakan (*collision box* tong sampah), penghitung skor dinamis, dan nyawa berbasis kesempatan.
* **Adaptasi "Musuh" (*Enemies/Hazards*)**: Sampah misterius beracun/B3 atau sampah lapuk yang turun lebih cepat dan tidak boleh langsung disentuh sebelum pemain mengidentifikasinya.
* **Adaptasi "Power-ups" (*Scaffolding Tools*)**:
  * *Kaca Pembesar Sains*: Menjeda waktu selama 5 detik dan menampilkan tulisan bahan penyusun objek saat disentuh.
  * *Truk Kompos*: Mengosongkan layar dari sampah organik secara otomatis sebagai hadiah kombo pilah benar.

#### E. Antarmuka / HUD Konseptual (*Head-Up Display*)
* **Sudut Kiri Atas**: Indikator Nyawa (3 Ikon Daun Hijau; berubah layu/gugur jika salah memilah).
* **Bagian Tengah Atas**: Papan Skor Konservasi dan *Streak Multiplier* (misal: "3x Combo!").
* **Sudut Kanan Atas**: Tombol Jeda (*Pause*) dan Pengatur Volume Audio.
* **Area Bawah Layar**: Dua tong sampah dengan mulut terbuka lebar dan ikon piktogram yang jelas (Ikon Daun pada Tong Hijau, Ikon Botol/Daur Ulang pada Tong Kuning).

### 3. Tabel Dekonstruksi MDA + 4 Lapisan DPE Khusus EcoSort

Matriks ini membedah bagaimana aturan teknis (*Mechanics/Design*) diterjemahkan menjadi perilaku bermain (*Dynamics/Play*) hingga menghasilkan pengalaman emosional dan capaian belajar siswa (*Aesthetics/Experience*):

| Lapisan DPE | Elemen *Design* (Aturan / Komponen Guru) | Elemen *Play* (Interaksi Nyata Siswa) | Elemen *Experience / Affect* (Hasil Batin & Kognitif) | Penerapan Khusus pada EcoSort & *Graceful Failure* |
| :--- | :--- | :--- | :--- | :--- |
| **1. Learning Layer** | Kompetensi dasar IPA/Biologi: klasifikasi material organik (mudah terurai/biodegradable) vs. anorganik (sukar terurai). | Siswa aktif menganalisis asal bahan dari setiap sampah yang muncul sebelum mengambil keputusan motorik. | Siswa membangun pemahaman intuitif bahwa sampah bukan sekadar kotoran, melainkan material dengan siklus hidup berbeda. | **Prinsip Refleksi Belajar**: Saat sesi berakhir, muncul layar yang menguraikan berapa tahun masing-masing sampah yang gagal dipilah akan bertahan di bumi. |
| **2. Storytelling Layer** | Narasi pelestarian Taman Kota bersama maskot Kiko; taman berubah kondisinya sesuai performa pemain. | Siswa merasa bertanggung jawab melindungi lingkungan taman agar tidak berubah kumuh dan tercemar. | Empati lingkungan (*environmental empathy*), rasa kepemilikan (*agency*), dan kebanggaan menjadi pahlawan ekologi. | Lingkungan taman merespon: jika skor tinggi bunga bermekaran; jika salah, muncul kabut polusi tipis yang memotivasi siswa untuk memperbaikinya. |
| **3. Gameplay Layer (Mechanics & Dynamics)** | Aturan formal: Sampah jatuh, *drag-and-drop*, benar = `+10`, salah = `-1` nyawa, batas nyawa = `3`. | Ketegangan saat memilih antara kecepatan gerak tangan dengan ketepatan analisis jenis sampah (*time pressure*). | Rasa tertantang (*Challenge*), kepuasan saat berhasil kombo (*Sensation*), dan ketegangan positif (*Hard Fun*). | **Rancangan Graceful Failure**: Jika salah wadah, sampah **tidak langsung hancur menghilang**, melainkan membal keluar dengan lembut (*bounce back*), nyawa berkurang 1, dan muncul gelembung teks edukatif singkat: *"Ups! Plastik butuh 100 tahun untuk terurai, masukkan ke Tong Kuning ya!"* Siswa dipersilakan mencoba menyeretnya kembali. |
| **4. User Experience Layer** | Antarmuka bersih, kode warna kontras (Hijau Organik, Kuning Anorganik), audio responsif, tata letak proporsional. | Siswa langsung memahami fungsi tanpa perlu membaca teks panduan panjang (*intuitive usability*). | Rasa nyaman, keterlibatan penuh (*immersion*), bebas dari rasa frustrasi akibat kendala teknis kontrol. | *Feedback Audio*: Bunyi petikan harpa ceria untuk pilah benar; bunyi tetesan air lembut bernada rendah (bukan dengung sirine yang mempermalukan anak) saat salah. |

### 4. Draf Storyboard Sederhana (4 Layar Utama)

Berikut adalah panduan tata letak (*layout*) dan naskah interaksi untuk 4 layar utama:

#### Layar 1: Layar Judul (*Title / Splash Screen*)
* **Visual**:
  * Latar belakang: Ilustrasi taman kota kartun yang cerah dengan pepohonan rindang dan langit biru bersih.
  * Tengah: Logo utama *"EcoSort: Game Pilah Sampah"* berhuruf kayu ceria dengan maskot "Kiko" (anak laki-laki/perempuan dengan topi rimba) melambaikan tangan di samping dua tong sampah mini.
  * Bawah: Tombol besar bertuliskan **"MULAI BERMAIN"** (warna oranye terang) dan tombol kecil ikon roda gigi **"PENGATURAN"** serta ikon buku **"CARA BERMAIN"**.
* **Audio**: Musik akustik riang bertempo sedang (*cheerful acoustic guitar*).
* **Aksi Siswa**: Menyentuh tombol "MULAI BERMAIN" untuk langsung masuk ke layar pengenalan.

#### Layar 2: Layar Tutorial & Pengenalan (*Context & Scaffolding Screen*)
* **Visual**:
  * Maskot Kiko berdiri di tengah memegang papan tulis mini interaktif.
  * Kiko memperkenalkan dua tong sampah yang berdampingan:
    * *Tong Hijau*: Menampilkan gambar apel dan daun → bertuliskan teks besar *"ORGANIK: Sisa makanan, daun, bahan alami (Mudah Membusuk)"*.
    * *Tong Kuning*: Menampilkan gambar botol dan kaleng → bertuliskan teks besar *"ANORGANIK: Plastik, kaca, logam (Sukar Membusuk)"*.
  * Tantangan Latihan Bebas (*Mini Sandbox*): Terdapat 1 buah kulit pisang di tengah layar dengan panah berkedip mengarah ke tong hijau. Siswa diminta menyeretnya sebagai uji coba kontrol.
* **Audio**: Suara efek tiupan angin segar dan panduan suara ramah (*voice-over* narator): *"Tarik sampah ke tong yang cocok ya!"*
* **Aksi Siswa**: Siswa menyeret kulit pisang ke tong hijau → Bunyi "Tring!" → Tombol hijau **"SIAP BERMAIN!"** aktif di pojok kanan bawah.

#### Layar 3: Layar Arena Permainan & Umpan Balik (*Gameplay & In-Game Feedback*)
* **Visual**:
  * Area Atas: Latar pepohonan taman kota. HUD menampilkan Skor (kiri atas) dan 3 Daun Nyawa (kanan atas).
  * Area Tengah: Objek sampah (misal: botol plastik) perlahan meluncur turun secara vertikal.
  * Area Bawah: Tong Hijau (kiri bawah) dan Tong Kuning (kanan bawah).
  * *Momen Umpan Balik*:
    * *Kondisi Benar*: Sampah masuk tong kuning → Muncul partikel bintang berkilau, angka `"+10"` melayang ke atas, dan maskot Kiko melompat gembira di sudut layar.
    * *Kondisi Salah (Graceful Failure)*: Siswa menyeret botol plastik ke tong hijau → Tong hijau menggelengkan tutupnya, botol membal ke tengah, 1 daun nyawa berubah transparan/gugur, dan muncul balon dialog singkat: *"Botol plastik tidak bisa membusuk jadi tanah! Pindahkan ke tong kuning!"*
* **Audio**: Denting keberhasilan ceria saat benar; bunyi denting lembut bernada netral saat salah memilah.
* **Aksi Siswa**: Mengamati, mengambil keputusan klasifikasi, dan menyeret sampah secara dinamis.

#### Layar 4: Layar Hasil & Refleksi (*Results & Debriefing Screen*)
* **Visual**:
  * Bingkai piagam kayu ramah lingkungan di tengah layar:
    * Judul: *"Misi Pembersihan Selesai!"* disertai bintang prestasi (1 hingga 3 bintang berdasarkan persentase akurasi).
    * Statistik Belajar: Total Sampah Terselamatkan, Akurasi Pemilahan (misal: 90%), dan Skor Akhir.
    * *Kartu Fakta Refleksi (Debriefing)*: Menampilkan gambar salah satu sampah yang berhasil diselamatkan dengan fakta sains: *"Hebat! Kamu menyelamatkan 15 botol plastik. Tahukah kamu? Daur ulang botol ini menghemat energi setara menyalakan lampu selama 60 jam!"*
  * Bawah: Tombol **"MAIN LAGI"** (kiri) dan **"DISKUSI KELAS / LANJUT"** (kanan).
* **Audio**: Fanfare terompet keberhasilan pendek bernada kemenangan.
* **Aksi Siswa**: Membaca fakta dampak ekologis, merefleksikan hasil belajarnya, dan siap berdiskusi bersama guru atau mengulang untuk menyempurnakan strategi.

---

## Bagian E: Asesmen Modul 1 — Bank Soal Kuis HOTS & Panduan Tugas 1

*Instrumen asesmen komprehensif untuk Modul 1 (berbasis skenario kasus pemecahan masalah bagi guru dan pengembang instruksional, merujuk pada Winn, 2009; Hunicke dkk., 2004; Rogers, 2010; Kalmpourtzis, 2018; dan Plass dkk., 2015).*

### 1. Bank Soal Kuis Pilihan Ganda HOTS (12 Butir Berbasis Skenario Kasus)

#### Klaster A: Kerangka Kerja DPE (*Design, Play, and Experience Framework*)

##### Soal 1 (Relasi Kendali Perancang & *Mediated Experience*)
**Skenario**: Seorang guru Biologi merancang game simulasi ekosistem. Guru tersebut telah menyusun aturan interaksi antar-spesies secara sangat presisi pada lembar desain dan berekspektasi seluruh siswa akan merasakan kepuasan intelektual (*satisfaction*) yang seragam saat berhasil menyeimbangkan rantai makanan. Namun saat dimainkan di kelas, sekelompok siswa justru merasa cemas dan frustrasi karena gaya bermain mereka yang impulsif.  
Berdasarkan relasi *Designer → Design → Play → Experience* menurut Brian M. Winn (2009), mengapa fenomena ini terjadi?
* **A.** Guru melakukan kesalahan teknis dalam memprogram mekanisme game sehingga aturan gagal diterjemahkan oleh komputer.
* **B.** Guru hanya memiliki kendali langsung atas lapisan *Design*, sedangkan *Play* merupakan pengalaman yang dimediasi oleh latar belakang dan karakteristik individual siswa yang memunculkan *Experience* yang beragam.
* **C.** Guru mengabaikan lapisan *Technology*, sehingga perangkat keras sekolah membatasi terciptanya emosi positif siswa.
* **D.** Guru gagal merancang *storytelling* yang kuat, padahal narasi adalah satu-satunya lapisan yang menentukan emosi pemain.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Winn (2009) menegaskan bahwa perancang hanya memiliki kendali langsung atas rancangannya (*Design*). Tahap bermain (*Play*) dimediasi oleh latar belakang kognitif, emosional, dan sosial siswa, sehingga pengalaman batin (*Experience*) tidak dapat didikte secara mutlak oleh guru.

##### Soal 2 (Hierarki Pengaruh Antar-Lapisan / *Influence Between Layers*)
**Skenario**: Tim pengembang game sejarah mendapati adanya konflik desain: mekanisme pertempuran taktis (*Gameplay Layer*) yang sangat seru dan adiktif menuntut siswa untuk dapat memenangkan perang kemerdekaan dalam waktu 3 menit. Namun, mekanisme kilat ini memotong fakta historis krusial tentang perundingan diplomasi yang wajib diajarkan sesuai kurikulum (*Learning Layer*).  
Sesuai panduan resolusi konflik antar-lapisan DPE (Winn, 2009), langkah keputusan apa yang wajib diambil oleh tim?
* **A.** Mengorbankan tujuan pembelajaran sejarah demi mempertahankan keseruan mekanisme bermain (*gameplay*).
* **B.** Mengubah narasi cerita (*Storytelling Layer*) agar sejarah tampak fiktif sehingga siswa tidak bingung.
* **C.** Menyesuaikan mekanisme gameplay agar tunduk pada capaian belajar, karena *Learning Layer* adalah lapisan teratas yang paling tidak boleh mengalah (*least malleable*).
* **D.** Mengganti teknologi game engine (*Technology Layer*) agar pertempuran dan perundingan dapat berjalan simultan.
* **Kunci Jawaban**: **C**
* **Alasan Berdasarkan Sumber**: Winn (2009) menetapkan aturan bahwa jika terjadi benturan desain antar-lapisan, resolusi diselesaikan secara *top-down*. Pada game edukatif, *Learning Layer* adalah tujuan utama yang paling kaku (*least malleable*), sedangkan *Gameplay* dan *User Experience* bersifat paling lentur (*most malleable*) dan harus menyesuaikan diri dengan sasaran pembelajaran.

##### Soal 3 (Terminologi & Esensi *Affect* vs. *Aesthetics*)
**Skenario**: Dalam menyusun dokumen game edukasi Matematika, seorang perancang mencantumkan bahwa "Aesthetics" dari permainannya adalah grafis 3D piksel yang indah dan musik orkestra yang megah. Evaluator mengoreksi bahwa perancang tersebut salah memahami esensi lapisan ketiga DPE.  
Mengapa Brian M. Winn (2009) secara eksplisit mengganti istilah *"Aesthetics"* dari MDA menjadi *"Affect"* pada lapisan *Gameplay Layer* di kerangka DPE?
* **A.** Karena istilah estetika hanya berlaku untuk karya seni rupa murni, bukan untuk multimedia komputer.
* **B.** Untuk menegaskan bahwa yang dimaksud adalah respon emosional/psikologis siswa (seperti rasa penasaran, tantangan, atau kepuasan) yang bangkit akibat aturan mekanika, bukan sekadar keindahan visual grafis.
* **C.** Karena game edukasi tidak membutuhkan elemen visual grafis dan musik latar sama sekali.
* **D.** Agar istilah tersebut dapat diselaraskan dengan fungsi koding logika variabel dalam *game engine*.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Winn (2009) mengubah *Aesthetics* menjadi *Affect* karena istilah estetika sering disalahartikan sebatas keindahan visual/seni grafis. *Affect* merupakan istilah psikologis yang berfokus pada dinamika emosi, hasrat, dan motivasi yang dirasakan siswa saat berinteraksi dengan aturan main.

##### Soal 4 (Perbedaan Fundamental MDA vs. DPE)
**Skenario**: Seorang desainer game komersial diminta membantu sekolah merancang game pembelajaran sains. Ia bersikeras hanya menggunakan kerangka kerja MDA (*Mechanics, Dynamics, Aesthetics*) murni tanpa perlu menggunakan kerangka DPE karena menganggap keduanya identik.  
Kelemahan fatal apa yang akan terjadi pada game edukasi yang dirancang jika hanya mengandalkan kerangka kerja MDA murni?
* **A.** Game tersebut tidak akan bisa diprogram menggunakan bahasa pemrograman modern.
* **B.** MDA berfokus pada optimalisasi faktor kesenangan (*fun factor*) game hiburan dan tidak memiliki kosakata untuk mengintegrasikan capaian pedagogis, narasi edukatif, dan konteks didaktis pembelajaran.
* **C.** MDA melarang adanya sistem skor dan pencatatan nyawa bagi pemain.
* **D.** MDA hanya dapat diterapkan pada game fisik papan (*board game*), bukan game digital.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Hunicke dkk. (2004) dan Winn (2009) menjelaskan bahwa MDA bersifat *gameplay-centric* untuk game komersial. MDA belum mencakup integrasi disiplin pedagogi (*Learning Layer*) dan keterbacaan antarmuka edukatif yang merupakan esensi utama *serious games*.

##### Soal 5 (Dinamika pada *User Experience Layer*)
**Skenario**: Sebuah game edukasi Fisika memiliki materi yang sangat akurat dan mekanika puzzle yang brilian. Namun saat dimainkan, siswa kebingungan karena ukuran tombol interaksi terlalu kecil, teks petunjuk rumus tertutup oleh indikator animasi, dan navigasi menu tidak memiliki tombol kembali. Hal ini menyebabkan siswa menyerah sebelum mencapai materi inti.  
Berdasarkan DPE Framework, kegagalan ini berakar pada ketidakmampuan perancang dalam menyelaraskan:
* **A.** Elemen *User Interface* pada *User Experience Layer* yang menghambat *Interactivity*, sehingga menggagalkan terciptanya *Engagement* (keterlibatan belajar siswa).
* **B.** Elemen *Pedagogy* pada *Learning Layer* yang terlalu rumit bagi siswa sekolah dasar.
* **C.** Elemen *Narrative* pada *Storytelling Layer* yang tidak memiliki konflik dramatis.
* **D.** Elemen *Dynamics* pada *Gameplay Layer* yang terlalu lambat durasinya.
* **Kunci Jawaban**: **A**
* **Alasan Berdasarkan Sumber**: Pada DPE Framework, lapisan *User Experience* terdiri dari rancangan antarmuka (*User Interface*), proses interaksi siswa (*Interactivity*), dan hasil keterlibatan (*Engagement*). Antarmuka yang buruk menimbulkan beban kognitif luar (*extraneous load*) yang memutus interaktivitas dan menggagalkan keterlibatan belajar.

##### Soal 6 (Peran *Technology Layer* sebagai Fondasi)
**Skenario**: Seorang guru ingin membuat prototipe cepat (*rapid prototyping*) dari ide game matematika interaktifnya sebelum membuatnya dalam bentuk aplikasi digital. Guru tersebut mewujudkannya dalam bentuk kartu cetak dan papan kertas (*paper prototype*).  
Bagaimana DPE Framework memandang peran *Technology Layer* dalam kasus prototipe kertas ini?
* **A.** Prototipe kertas dianggap menyalahi kerangka DPE karena DPE secara eksklusif hanya berlaku untuk perangkat lunak digital.
* **B.** Kertas dan spidol berfungsi sebagai *Technology Layer* yang memvalidasi *Learning Layer* dan *Gameplay*, meskipun aspek antarmuka (*UI*) akan terasa berbeda saat nanti dipindahkan ke media digital.
* **C.** Prototipe kertas tidak memiliki lapisan *Technology*, melainkan langsung melompat ke lapisan *Gameplay*.
* **D.** Teknologi fisik membuat lapisan *Storytelling* tidak dapat diimplementasikan secara valid.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Winn (2009) menegaskan bahwa *Technology Layer* adalah media fisik maupun digital tempat game diwujudkan. Prototipe kertas menggunakan teknologi kertas/papan untuk menguji validitas belajar dan mekanika secara cepat, meskipun antarmukanya berbeda dari versi digital akhir.

#### Klaster B: Penyusunan Dokumen Desain Game (*GDD*) & Mekanika Belajar

##### Soal 7 (Prinsip *Living Document* & *Doorstop Syndrome*)
**Skenario**: Sebelum memulai produksi game edukasi, seorang perancang instruksional menghabiskan waktu 4 bulan menyusun dokumen rancangan setebal 350 halaman yang mendikte setiap detail animasi dan dialog. Ketika diuji coba pada minggu pertama, siswa menemukan bahwa mekanika utamanya membosankan. Perancang menolak mengubah aturan tersebut karena "sudah tertulis resmi di dokumen".  
Berdasarkan Scott Rogers (2010) dan George Kalmpourtzis (2018), kesalahan fatal perancang tersebut adalah:
* **A.** Menggunakan format digital alih-alih mencetaknya di kertas tebal.
* **B.** Terjebak dalam *The Doorstop Syndrome* dan melupakan hakikat GDD sebagai *living document* yang bersifat cair (*liquid*) dan wajib beradaptasi terhadap hasil uji coba (*playtesting*).
* **C.** Tidak menyertakan formula matematika algoritma di setiap bab dokumen.
* **D.** Menyusun dokumen terlalu singkat sehingga anggota tim produksi kekurangan data.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Scott Rogers (2010) dan Kalmpourtzis (2018) memperingatkan bahaya *Doorstop Syndrome*. GDD adalah dokumen hidup (*living document*) yang bersifat cair (*liquid*) dan harus terus disempurnakan berdasarkan temuan saat *playtesting*, bukan dokumen kaku yang menghambat perbaikan.

##### Soal 8 (Anatomi *One-Sheet Proposal* & Formula *Elevator Pitch*)
**Skenario**: Seorang guru mempresentasikan proposal game edukasi membaca di hadapan kepala sekolah: *"Game kami adalah media edukasi digital berbasis gamifikasi abad 21 yang memanfaatkan teknologi interaktif untuk meningkatkan literasi membaca siswa secara komprehensif dan bermakna."* Kepala sekolah kesulitan membayangkan seperti apa sebenarnya game tersebut dimainkan.  
Kelemahan *elevator pitch* tersebut dan perbaikan yang tepat menurut formula Scott Rogers (2010) adalah:
* **A.** Terlalu pendek; seharusnya guru membacakan seluruh rancangan 10 halaman dokumen.
* **B.** Terlalu abstrak tanpa analogi mekanika; seharusnya menggunakan formula komparasi tajam **"X bertemu Y"** (misal: *"Scrabble bertemu Tetris; siswa menyusun balok huruf yang jatuh menjadi kata sebelum menumpuk"*).
* **C.** Tidak mencantumkan estimasi biaya pembuatan server dan koding engine.
* **D.** Menggunakan istilah "game", padahal di lingkungan sekolah wajib disebut "lembar kerja interaktif".
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Rogers (2010) menekankan bahwa *elevator pitch* pada *One-Sheet* harus mampu memikat dalam 30 detik melalui komparasi konkret **"X meets Y"** yang langsung memvisualisasikan mekanika inti dan atmosfer bermain kepada pemangku kepentingan.

##### Soal 9 (Adaptasi *Ten-Page Design Document* untuk Pendidikan)
**Skenario**: Saat mengadaptasi *Ten-Page Document* milik Scott Rogers untuk game edukasi IPA, seorang guru bingung mengisi Halaman 8 (*Power-ups*) dan Halaman 9 (*Enemies & Bosses*) karena merasa materi rantai makanan tidak memiliki unsur kekerasan, perkelahian, atau senjata sihir.  
Bagaimana adaptasi pedagogis yang tepat dan elegan untuk kedua komponen tersebut?
* **A.** Menghapus total Halaman 8 dan Halaman 9 dari GDD karena tidak sesuai dengan norma dunia pendidikan.
* **B.** Mengubah *Power-ups* menjadi senjata peluru beracun, dan *Enemies* menjadi monster luar angkasa yang menculik hewan.
* **C.** Mengadaptasi *Power-ups* menjadi instrumen bantuan belajar (*scaffolding/hints*), serta *Enemies & Bosses* menjadi rintangan miskonsepsi siswa dan tugas unjuk kerja integratif bab.
* **D.** Mengganti halaman tersebut dengan lembar daftar nilai ulangan harian siswa.
* **Kunci Jawaban**: **C**
* **Alasan Berdasarkan Sumber**: Dalam adaptasi desain instruksional dari buku Rogers (2010) dan Plass dkk. (2015), elemen *Power-ups* ditransformasikan menjadi perancah kognitif (*scaffolding tools/hints*), sedangkan *Enemies/Bosses* diadaptasi menjadi jebakan miskonsepsi umum (*distractors*) dan evaluasi pemecahan masalah yang komprehensif.

##### Soal 10 (Perumusan *Core Gameplay Loop* Endogen vs. Eksogen)
**Skenario**: Sebuah game matematika dirancang dengan alur: *Pemain mengendarai mobil balap di lintasan; setiap 30 detik, mobil berhenti mendadak dan muncul pop-up kuis pilihan ganda teks tentang pecahan. Jika benar, mobil berjalan lagi.*  
Berdasarkan teori desain game edukatif (Plass dkk., 2015; Winn, 2009), game balap tersebut dikritik karena mengalami sindrom *"Chocolate-Coated Cabbage"*. Mengapa demikian?
* **A.** Karena grafis mobil balap tidak disukai oleh siswa perempuan.
* **B.** Karena mekanika bermainnya bersifat eksogen; aksi mengemudi mobil tidak ada hubungannya secara intrinsik dengan pemahaman konsep pecahan matematika.
* **C.** Karena durasi waktu jeda 30 detik terlalu singkat bagi siswa sekolah dasar.
* **D.** Karena game tersebut tidak menggunakan sistem papan peringkat (*leaderboard*).
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Winn (2009) dan Plass dkk. (2015) membedakan antara game eksogen (materi ajar hanya ditempelkan di atas game yang tidak relevan) dengan game endogen (mekanika bermain mengejawantahkan materi belajar secara intrinsik, seperti memotong balok untuk memahami pecahan pada *Slice Fractions*).

##### Soal 11 (Penyelarasan *Learning Mechanics* ke *Assessment Mechanics*)
**Skenario**: Guru Sejarah merancang tujuan belajar: *"Siswa mampu mengevaluasi (C5) keabsahan sumber sejarah primer dan sekunder."* Di dalam game, guru menerapkan mekanika utama di mana siswa menembak balon bertuliskan tahun peristiwa sejarah secepat mungkin.  
Kelemahan paling mendasar dari integrasi mekanika tersebut adalah:
* **A.** Mekanika menembak balon hanya melatih refleks motorik dan ingatan hafalan (C1), sehingga terjadi ketidakselarasan (*mismatch*) antara *Learning Mechanics* dengan target kognitif evaluasi (C5).
* **B.** Game tersebut seharusnya dibuat dalam bentuk permainan kartu fisik, bukan game aksi digital.
* **C.** Siswa tidak diberikan batasan amunisi saat menembak balon sejarah.
* **D.** Balon bukan representasi visual yang tepat untuk pahlawan nasional.
* **Kunci Jawaban**: **A**
* **Alasan Berdasarkan Sumber**: Jan L. Plass dkk. (2015) serta Winn (2009) menekankan pentingnya *Evidence-Based Design*. Aksi interaktif (*Learning Mechanics*) yang dilakukan siswa di dalam game wajib mencerminkan tingkat operasi mental dari tujuan instruksional yang dituju (Taksonomi Bloom).

##### Soal 12 (Prinsip *Graceful Failure* dalam Siklus Tantangan-Respon-Umpan Balik)
**Skenario**: Pada game pemilahan zat kimia, ketika siswa salah memasukkan larutan asam ke dalam wadah yang salah, game langsung membunyikan sirine keras, menampilkan layar tulisan merah menyala *"KAMU GAGAL TOTAL! NILAI 0!"*, dan mengunci permainan sehingga siswa harus mengulang dari awal babak 1. Akibatnya siswa merasa cemas dan enggan mencoba kembali.  
Bagaimana memperbaiki siklus umpan balik tersebut agar memenuhi prinsip *Graceful Failure*?
* **A.** Menghapus seluruh kondisi salah agar siswa selalu menang tanpa tantangan.
* **B.** Menyajikan konsekuensi logis secara visual (misal: larutan berasap netral), memberikan umpan balik formatif tentang penyebab kimiawinya, serta menyediakan kesempatan mencoba kembali (*retry/scaffolding*).
* **C.** Menambahkan waktu hukuman menunggu (*penalty cooldown*) selama 5 menit sebelum game bisa dibuka kembali.
* **D.** Mengurangi jumlah soal kimia menjadi hanya satu jenis larutan saja.
* **Kunci Jawaban**: **B**
* **Alasan Berdasarkan Sumber**: Dalam game edukasi, kegagalan adalah media belajar produktif (*productive failure*). Prinsip *graceful failure* menuntut umpan balik yang informatif, mereduksi kecemasan kegagalan fatal, dan mendorong refleksi kognitif melalui kesempatan mencoba kembali.

#### Kunci Jawaban Singkat
1. **B** | 2. **C** | 3. **B** | 4. **B** | 5. **A** | 6. **B** | 7. **B** | 8. **B** | 9. **C** | 10. **B** | 11. **A** | 12. **B**

---

### 2. Panduan & Rubrik Tugas 1 (Modul 1): Draf Awal GDD Ringkas (Menerapkan Templat dengan Acuan EcoSort)

#### A. Petunjuk Pengerjaan Langkah demi Langkah (Bagi Peserta Pelatihan)
1. **Pilih Topik Pembelajaran & Identifikasi Masalah Kognitif**:
   * Tentukan 1 mata pelajaran, jenjang kelas/usia siswa, dan 1 Capaian Pembelajaran / Kompetensi Dasar yang selama ini sulit dipahami siswa (sering memicu miskonsepsi).
2. **Pelajari Studi Kasus Acuan (*Benchmarking EcoSort*)**:
   * Jadikan rancangan *EcoSort: Game Pilah Sampah* sebagai standar acuan: perhatikan bagaimana konsep klasifikasi sampah organik/anorganik diwujudkan menjadi aksi seret-lepas (*drag-and-drop*) langsung ke tong sampah, bukan kuis pilihan ganda teks.
3. **Isi Konsep One-Sheet (Scott Rogers) mengikuti contoh EcoSort**:
   * Tuliskan judul, target audiens, formula *elevator pitch* ("X bertemu Y"), 5 keunggulan unik (USP) edukatif, serta 2 game pembanding (*comps*).
4. **Isi Siklus Inti Belajar-Bermain (*Core Gameplay Loop*)**:
   * Tuliskan dengan pola yang sama seperti EcoSort siklus *Tantangan (Challenge) → Respon Interaktif (Response) → Umpan Balik (Feedback)*. Pastikan aksi bermain merefleksikan proses kognitif secara endogen.
5. **Isi Matriks MDA & 4 Lapisan DPE**:
   * Tempatkan elemen rancangan Anda ke dalam 4 lapisan: *Learning*, *Storytelling*, *Gameplay*, dan *User Experience Layer*, lengkap dengan rancangan penanganan kegagalan yang ramah siswa (*graceful failure*).
6. **Format Pengumpulan**:
   * Isi templat ringkas di bawah ini (maksimal 2 halaman dokumen teks/PDF) dan unggah ke portal pelatihan sebelum batas waktu yang ditentukan.

#### B. Templat Isian Ringkas: Draf GDD Game Edukatif (1–2 Halaman)

```text
================================================================================
                    DRAF DOKUMEN DESAIN GAME EDUKATIF (GDD RINGKAS)
================================================================================

BAGIAN 1: IDENTITAS PROYEK & ONE-SHEET PROPOSAL
--------------------------------------------------------------------------------
1. Judul Game           : [Tuliskan nama game yang memikat dan relevan]
2. Mata Pelajaran/Topik : [Contoh: IPA / Matematika / Bahasa / Sejarah]
3. Sasaran Siswa & Usia : [Contoh: Siswa SMP Kelas 7, Usia 12–13 Tahun]
4. Platform Sasaran     : [Web HTML5 / Android / Tablet / dsb.]
5. Peringkat Kelayakan  : [Everyone (E) / Early Childhood]
6. Ringkasan & Elevator Pitch:
   • Elevator Pitch (Formula "X meets Y"):
     "[Game Populer X] bertemu [Materi Pelajaran Y]; pemain melakukan [Aksi Kunci] untuk mencapai [Tujuan Edukatif]."
   • Narasi Ringkas:
     [1-2 paragraf: latar belakang dunia game, masalah yang dihadapi, dan peran siswa].

7. 5 Poin Keunggulan Unik (Unique Selling Points - USP):
   1. [Keunggulan mekanika bermain yang terintegrasi materi]
   2. [Pemanfaatan perancah kognitif / scaffolding]
   3. [Asesmen terselubung / stealth assessment tanpa kecemasan tes]
   4. [Pendekatan narasi kontekstual]
   5. [Aksesibilitas kontrol yang intuitif]

8. Produk Pembanding Serupa (Similar Products / Comps):
   • [Judul Game Komersial/Edukatif 1]: [Aspek mekanika pembanding]
   • [Judul Game Komersial/Edukatif 2]: [Aspek visual/antarmuka pembanding]

--------------------------------------------------------------------------------
BAGIAN 2: SIKLUS INTI BELAJAR-BERMAIN (CORE GAMEPLAY LOOP)
--------------------------------------------------------------------------------
A. Siklus Mikro (Hitungan Detik):
   1. Tantangan Belajar (Challenge) : [Apa persoalan/objek yang muncul di layar?]
   2. Tindakan Siswa (Response)      : [Aksi fisik/input apa yang dilakukan siswa?]
   3. Umpan Balik Sistem (Feedback) : [Bagaimana game merespon (efek visual, suara, skor)?]

B. Siklus Makro (Sesi Belajar 5–15 Menit):
   [Jelaskan bagaimana akumulasi keberhasilan mikro membuka level baru, topik baru, atau lencana capaian].

--------------------------------------------------------------------------------
BAGIAN 3: MATRIKS DEKONSTRUKSI MDA & 4 LAPISAN DPE
--------------------------------------------------------------------------------
1. LEARNING LAYER:
   • Capaian Belajar (Bloom) : [Kata Kerja Operasional terukur, misal: Menganalisis C4]
   • Materi Pembelajaran     : [Konsep materi pokok yang dipelajari]
   • Learning Mechanics (LM) : [Tindakan bermain yang melatih konsep tersebut]
   • Assessment Mechanics    : [Bukti apa yang terekam sistem sebagai tanda siswa paham?]

2. STORYTELLING LAYER:
   • Peran Karakter Siswa    : [Siapa yang diperankan siswa di dunia game?]
   • Latar Dunia Permainan   : [Lingkungan belajar kontekstual yang dihadirkan]
   • Konflik Naratif         : [Tantangan cerita yang memotivasi siswa bertindak]

3. GAMEPLAY LAYER (MECHANICS, DYNAMICS, AFFECT):
   • Mekanika Inti (Rules)   : [Aturan menang/kalah, penambahan skor, sistem nyawa]
   • Dinamika Bermain        : [Interaksi nyata yang muncul, misal: ketegangan waktu]
   • Respon Afektif (Affect) : [Emosi yang diharapkan muncul: penasaran, bangga, tertantang]
   • Graceful Failure Design : [Apa yang terjadi saat siswa salah/gagal? Bagaimana sistem 
                               memberikan umpan balik konstruktif tanpa menghukum mati?]

4. USER EXPERIENCE & TECHNOLOGY LAYER:
   • Skema Kontrol Siswa     : [Sentuhan layar, seret-lepas, klik mouse, dll.]
   • Tata Letak HUD / Layar  : [Informasi penting apa saja yang tampil di layar?]
   • Kesiapan Teknologi      : [Alasan pemilihan platform sesuai sarana sekolah]
================================================================================
```

#### C. Rubrik Penilaian Analitik (Skala 100 Poin)

| Kriteria Penilaian | Bobot | Sangat Baik (86–100) | Baik (71–85) | Cukup (56–70) | Perlu Perbaikan (≤ 55) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1. Ketepatan Menerapkan Tujuan Belajar ke Mekanika (*Learning Mechanics*)** | **30%** | Tujuan ditulis dengan kata kerja terukur (Bloom); aksi bermain meniru pola *EcoSort* sehingga langsung melatih konsep materi, bukan kuis tempelan. | Tujuan belajar jelas. Mekanika bermain terkait erat dengan materi, namun masih ada elemen kuis teks terpisah yang agak memotong alur bermain. | Tujuan belajar terlalu umum/luas. Mekanika bermain sebagian besar bersifat eksogen (kuis tempelan di sela game acak). | Tidak ada integrasi antara materi belajar dengan mekanika game (materi hanya teks bacaan pasif). |
| **2. Kelengkapan *One-Sheet Proposal* sesuai Templat** | **20%** | 8 komponen terisi lengkap dan tepat; *elevator pitch* memakai pola **"X meets Y"**; 5 USP relevan dengan materi. | Memuat seluruh komponen wajib. *Elevator pitch* jelas namun formula komparasi kurang tajam. USP deskriptif dan logis. | 1–2 komponen minor terlewatkan. *Elevator pitch* berupa paragraf umum tanpa analogi mekanika yang jelas. | Komponen tidak lengkap. Proposal tidak mampu menggambarkan bentuk dan genre permainan. |
| **3. Ketepatan Mengisi Siklus Bermain (*Core Loop*)** | **20%** | Siklus mikro (*Challenge–Response–Feedback*) dan makro terisi lengkap, runtut, dan konsisten dengan pola contoh *EcoSort*. | Siklus bermain jelas antara aksi dan umpan balik, namun alur makro (progresi jangka panjang) belum terurai mendalam. | Siklus bermain terlalu linier, monoton, atau umpan balik sistem belum dijelaskan secara konkret. | Tidak tampak adanya siklus bermain yang berulang; alur membingungkan atau jalan buntu (*deadlock*). |
| **4. Ketepatan Mengisi Lapisan DPE & *Graceful Failure*** | **20%** | Keempat lapisan DPE terisi pada tempat yang benar (tidak tertukar); tersedia contoh umpan balik mendidik dan kesempatan mencoba ulang saat siswa salah. | Memetakan 4 lapisan DPE dengan baik. Rancangan saat siswa salah sudah memuat umpan balik korektif, meski kesempatan mencoba kembali masih agak terbatas. | Pemetaan 4 lapisan masih tumpang tindih antara *Story* dan *Learning*. Saat siswa gagal, konsekuensi masih cenderung menghukum (*game over* instan). | Matriks DPE tidak dipahami; memperlakukan game edukasi sama persis dengan game komersial biasa tanpa pedagogi. |
| **5. Format, Keterbacaan, & Kelayakan Teknis** | **10%** | Dokumen memenuhi format hidup (*simple, clear, descriptive*). Skema kontrol ramah kognitif siswa dan sangat realistis diterapkan di sekolah. | Dokumen rapi dan terstruktur baik. Skema kontrol jelas dan layak diterapkan pada sarana sekolah target. | Dokumen agak bertele-tele (*doorstop tendency*) atau skema kontrol membutuhkan perangkat yang terlalu tinggi bagi siswa. | Dokumen sangat kaku, sulit dipahami, atau menuntut teknologi yang mustahil diakses sekolah target. |

#### D. Panduan Konversi Skor Akhir
> **Nilai Akhir** = `(Skor K1 × 0,30) + (Skor K2 × 0,20) + (Skor K3 × 0,20) + (Skor K4 × 0,20) + (Skor K5 × 0,10)`

* **Rentang Predikat**:
  * **90 – 100**: *Istimewa (Draf Siap Menjadi Pegangan Praktik Modul 2–4)*
  * **80 – 89**: *Sangat Baik (Perlu Penyesuaian Minor pada Parameter Umpan Balik)*
  * **70 – 79**: *Cukup (Lengkapi Bagian yang Belum Mengikuti Pola Contoh)*
  * **< 70**: *Perbaiki Draf Bersama Umpan Balik Pengampu*

> **Catatan progresi Bloom:** Tugas 1 menilai ketepatan *menerapkan* templat (C3). Kualitas rancangan akhir (C6) dinilai pada Proyek Akhir Modul 5 melalui GDD final.

---

## Daftar Referensi Utama Modul 1

1. **Plass, J. L., Homer, B. D., & Kinzer, C. K. (2015).** Foundations of game-based learning. *Educational Psychologist, 50*(4), 258–283. https://doi.org/10.1080/00461520.2015.1122533
2. **Hunicke, R., LeBlanc, M., & Zubek, R. (2004).** MDA: A formal approach to game design and game research. *AAAI Workshop on Challenges in Game AI*.
3. **Winn, B. M. (2009).** The Design, Play, and Experience Framework. Dalam R. E. Ferdig (Ed.), *Handbook of Research on Effective Electronic Gaming in Education* (hlm. 1010–1024). IGI Global.
4. **Rogers, S. (2010).** *Level Up! The Guide to Great Video Game Design.* John Wiley & Sons.
5. **Kalmpourtzis, G. (2018).** *Educational Game Design Fundamentals: A Journey to Creating Intrinsically Motivating Learning Experiences.* CRC Press.
