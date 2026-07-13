Selamat datang kembali dalam mata pelajaran **Koding dan Kecerdasan Artifisial**. Pada Bab 1, kalian telah memahami bahwa algoritma adalah urutan langkah-langkah logis untuk menyelesaikan masalah. Namun, dalam dunia nyata maupun dalam sistem komputer, alur kerja tidak selalu berjalan lurus dari atas ke bawah. Program komputer yang cerdas harus mampu mengambil keputusan secara otomatis dan mengulang suatu pekerjaan yang melelahkan tanpa melakukan kesalahan.

Pada **Bab 2** ini, kita akan membedah secara mendalam mengenai **Struktur Dasar Algoritma: Sekuens, Percabangan, dan Perulangan**. Pemahaman bab ini adalah fondasi paling vital sebelum kalian mulai menulis program menggunakan bahasa pemrograman text seperti Python pada pertemuan berikutnya.

Berikut adalah materi bacaan, bank pengetahuan, dan tugas individu kalian.

---

# **BAB 2: ALGORITMA DAN PEMROGRAMAN – STRUKTUR DASAR ALGORITMA**

### **A. Pendahuluan: Memahami Pola Instruksi di Dunia Industri**

Mengapa program komputer dapat mengendalikan mesin-mesin canggih di pabrik, bengkel, atau studio desain? Jawabannya adalah karena program tersebut dibangun menggunakan kombinasi dari tiga struktur logika dasar.

Sebagai contoh, sebuah mesin jahit komputerisasi dapat menjahit motif bordir yang sama sebanyak seratus kali (Perulangan). Sebuah sistem injeksi motor matic dapat mengatur volume bahan bakar berdasarkan suhu mesin (Percabangan). Dan proses menyalakan perangkat audio digital selalu mengikuti prosedur baku langkah demi langkah (Sekuens).

Dengan menguasai ketiga struktur dasar ini, kalian akan mampu merancang sistem logika yang efisien untuk menyelesaikan berbagai masalah komputasi dan teknik di bidang keahlian kalian masing-masing.

---

### **B. Materi Konseptual: Tiga Pilar Struktur Algoritma**

Setiap program komputer di dunia ini, serumit apa pun strukturnya, selalu dibentuk oleh tiga struktur dasar berikut:

| Struktur Dasar | Pengertian Akademis | Karakteristik Utama |
| --- | --- | --- |
| **Sekuens (*Sequence*)** | Urutan langkah-langkah logis yang dieksekusi oleh komputer secara berurutan, dimulai dari baris pertama hingga baris terakhir, tanpa adanya lompatan atau pilihan kondisi. | Linear, pasti baris demi baris, tidak ada percabangan arah. |
| **Percabangan (*Selection*)** | Struktur kontrol yang memungkinkan program memilih salah satu dari beberapa jalur tindakan yang tersedia, berdasarkan pemenuhan suatu kondisi atau syarat logis tertentu. | Memeriksa kondisi (Benar/Salah), menghasilkan keputusan tindakan. |
| **Perulangan (*Looping*)** | Struktur kontrol yang menginstruksikan komputer untuk menjalankan satu atau beberapa langkah secara berulang-ulang hingga batas jumlah yang ditentukan atau selama syarat tertentu terpenuhi. | Otomatisasi proses, menghemat penulisan baris algoritma secara berulang. |

#### **1. Struktur Sekuens (Runtunan)**

Struktur sekuens adalah struktur yang paling sederhana. Komputer membaca instruksi seperti kita membaca buku: dari atas ke bawah, baris demi baris. Instruksi kedua tidak akan pernah dikerjakan sebelum instruksi pertama selesai dieksekusi.

#### **2. Struktur Percabangan (Pemilihan keputusan)**

Di dalam pemrograman, keputusan diambil berdasarkan evaluasi kondisi logis. Logika yang paling sering digunakan adalah instruksi `Jika (Kondisi) Maka (Tindakan A), Jika Tidak Maka (Tindakan B)`.

* *Contoh logika dasar:* **Jika** nilai siswa $\ge$ 75, **Maka** status dinyatakan "TUNTAS". **Jika Tidak** (nilainya di bawah 75), **Maka** status dinyatakan "BELUM TUNTAS".

#### **3. Struktur Perulangan (Iterasi)**

Komputer memiliki keunggulan luar biasa dalam melakukan hal yang sama berulang kali dengan tingkat akurasi yang tetap konstan 100%. Perulangan membutuhkan tiga komponen utama: titik awal (counter), kondisi batas perulangan, dan perubahan nilai counter agar perulangan bisa berhenti (*finiteness*).

---

### **C. Studi Kasus Penerapan Struktur Algoritma Berdasarkan Jurusan**

#### **1. Jurusan Teknik Sepeda Motor (TSM)**

* **Sekuens (Prosedur Mengganti Oli Gardan Matic):**
1. Tempatkan sepeda motor pada standar tengah di lantai yang rata.
2. Buka baut pembuangan oli gardan menggunakan kunci ring yang sesuai.
3. Tunggu hingga oli lama habis mengalir keluar seluruhnya.
4. Pasang dan kencangkan kembali baut pembuangan oli.
5. Masukkan oli gardan baru melalui lubang pengisian hingga kapasitas standar terpenuhi.

* **Percabangan (Sistem Pengisian Aki Otomatis pada Smart Charger):**
* **Logika:** `Jika` sensor mendeteksi tegangan aki < 12V, `Maka` aktifkan mode pengisian cepat (*fast charging*). `Jika Tidak` (tegangan aki $\ge$ 12.6V), `Maka` ubah ke mode *trickle charge* atau hentikan pengisian untuk mencegah *overcharging*.


* **Perulangan (Pengencangan Baut Blok Silinder):**
* **Logika:** Lakukan pengencangan pada 4 baut blok silinder menggunakan kunci torsi. Ulangi gerakan pengetatan torsi secara silang untuk baut ke-1, ke-2, ke-3, hingga ke-4 agar tekanan permukaan merata.



---

#### **2. Jurusan Teknik Audio Video (TAV)**

* **Sekuens (Langkah Kalibrasi Alat Ukur Oscilloscope):**
1. Hubungkan kabel daya oscilloscope ke stopkontak jala-jala PLN.
2. Tekan tombol power untuk menyalakan perangkat dan tunggu layar menyala sempurna.
3. Pasang probe bnc pada kanal input 1 (CH1).
4. Hubungkan ujung probe ke terminal kalibrator internal (biasanya bertanda 2Vpp / 1kHz).
5. Atur posisi vertical dan horizontal hingga gelombang kotak (*square wave*) terlihat sempurna pada layar.


* **Percabangan (Sistem Proteksi Beban Lebih/Overload pada Power Amplifier):**
* **Logika:** `Jika` sensor suhu mendeteksi panas transistor final > 80°C, `Maka` putuskan arus ke beban speaker dengan mematikan komponen relay protektor. `Jika Tidak`, pertahankan relay dalam posisi terhubung (normal).


* **Perulangan (Prosedur Pemindaian Frekuensi Radio Otomatis / Auto-Scan):**
* **Logika:** Mulai dari frekuensi 87.5 MHz. `Ulangi` penambahan frekuensi sebesar 0.1 MHz `sampai` menyentuh batas frekuensi 108.0 MHz. Di setiap tahapan, periksa apakah ada sinyal stasiun siaran radio yang tertangkap.



---

#### **3. Jurusan Tata Busana (TB)**

* **Sekuens (Alur Memotong Bahan Tekstil untuk Busana):**
1. Gelar kain di atas meja potong yang rata dan pastikan tidak ada bagian yang mengkerut.
2. Letakkan seluruh komponen pola kertas di atas kain sesuai arah serat.
3. Sematkan jarum pentul pada sekeliling pola agar posisi kertas tidak bergeser.
4. Potong kain menggunakan gunting kain tajam tepat pada garis kampuh yang telah ditentukan.


* **Percabangan (Pengendalian Kecepatan Jalur Motor Mesin Jahit Digital):**
* **Logika:** `Jika` pedal injakan mesin ditekan secara penuh oleh kaki penjahit, `Maka` motor berputar pada kecepatan maksimum (1500 RPM). `Jika` pedal hanya ditekan setengah, `Maka` motor berputar pada kecepatan sedang (750 RPM).


* **Perulangan (Prosedur Membuat Jahitan Obras/Tepi Kain):**
* **Logika:** `Ulangi` gerakan jarum naik-turun dan mekanisme pisau pemotong kain secara terus-menerus `sampai` sensor atau mata penjahit melihat ujung lembaran kain sandangan telah habis terobras seluruhnya.



---

### **D. Rangkuman**

Struktur dasar algoritma adalah blok bangunan utama bagi setiap pembuatan program komputer. **Sekuens** memastikan proses berjalan teratur tanpa ada langkah yang terlewat. **Percabangan** memberikan kecerdasan pada sistem untuk memilih jalur tindakan terbaik ketika dihadapkan pada pilihan kondisi yang bervariasi. Sementara **Perulangan** memberikan efisiensi luar biasa bagi komputer untuk mengeksekusi tugas-tugas repetitif secara konsisten, cepat, dan akurat.

---

# **KNOWLEDGE BASED (Bank Pengetahuan)**

* **Sequence (Sekuens):** Alur eksekusi lurus yang menjamin semua instruksi dijalankan secara tertib dan berurutan dari atas ke bawah.
* **Selection (Percabangan):** Titik pengambilan keputusan logis dalam algoritma yang mengarahkan alur program ke cabang tertentu berdasarkan kondisi bernilai *True* (Benar) atau *False* (Salah).
* **Looping (Perulangan/Iterasi):** Eksekusi berulang dari blok instruksi yang sama selama kondisi pembuat loop masih terpenuhi secara logis.
* **Kondisi Logis:** Sebuah pernyataan atau ekspresi relasional (menggunakan operator seperti $>$, $<$, $\ge$, atau $=$) yang hasilnya hanya ada dua kemungkinan: Benar (*True*) atau Salah (*False*).
* **Counter:** Variabel penanda atau alat hitung angka di dalam struktur perulangan yang berfungsi memantau berapa kali suatu proses telah diulang agar loop tidak terjebak dalam *infinite loop*.

---

# **TUGAS INDIVIDU / ASESMEN SUMATIF**

**Petunjuk Pelaksanaan Tugas:**

1. Tugas ini bersifat mandiri dan wajib dikerjakan secara perseorangan pada Lembar Kerja Peserta Didik (LKPD) atau buku tugas koding kalian.
2. Gunakan kemampuan bernalar kritis kalian untuk menganalisis kebutuhan logika pada setiap soal.

**Instruksi Soal:**
Untuk setiap situasi di bawah ini, lakukan **dua (2) hal**:

* *Pertama:* Tentukan jenis **Struktur Algoritma yang Tepat** (apakah menggunakan Sekuens, Percabangan, atau Perulangan).
* *Kedua:* Tuliskan susunan **Algoritma Sederhananya** menggunakan bahasa sehari-hari yang runtut (wajib diawali kata **"Mulai"** dan diakhiri kata **"Selesai"**).

---

#### **Soal 1: Prosedur Menyalakan Komputer**

* **Tentukan Struktur:** ...................................................
* **Tuliskan Algoritma Sederhana:**
* 1. Mulai


* 2. ... *(lanjutkan langkah secara runtut)*


* 3. Selesai





#### **Soal 2: Menentukan Apakah Nilai Siswa Tuntas atau Belum**

* **Tentukan Struktur:** ...................................................
* **Tuliskan Algoritma Sederhana:**
* 1. Mulai


* 2. Masukkan angka nilai ujian siswa.


* 3. ... *(gunakan logika pengecekan kondisi jika-maka)*


* 4. Selesai





#### **Soal 3: Menampilkan Angka 1 Sampai 5 Dilayar**

* **Tentukan Struktur:** ...................................................
* **Tuliskan Algoritma Sederhana:**
* 1. Mulai


* 2. ... *(gunakan logika pengulangan angka secara otomatis)*


* 3. Selesai





#### **Soal 4: Memilih Menu Makanan Sesuai Uang yang Dimiliki**

* **Tentukan Struktur:** ...................................................
* **Tuliskan Algoritma Sederhana:**
* 1. Mulai


* 2. Periksa nominal uang di dompet.


* 3. ... *(buat opsi keputusan pemilihan menu berdasarkan jumlah uang)*


* 4. Selesai





---

*Kerjakan secara mandiri, teliti, dan penuh tanggung jawab. Pemahaman rancangan struktur logika ini akan langsung kita praktikkan pada komputer di laboratorium komputer minggu depan! Selamat belajar!*
