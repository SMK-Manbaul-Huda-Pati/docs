Selamat pagi/siang siswa-siswi Kelas X SMK yang luar biasa!

Senang bisa kembali membersamai kalian dalam mata pelajaran **Koding dan Kecerdasan Artifisial**. Setelah pada pertemuan sebelumnya kita telah memahami lingkungan dasar pemrograman Python serta konsep urutan instruksi (*sequence*), pada Bab 4 (Pertemuan 13) ini kita akan melangkah lebih dalam untuk membuat program yang bersifat interaktif. Program interaktif adalah program yang mampu menjalin komunikasi dua arah: meminta data dari Anda, mengolahnya, dan menampilkan hasilnya kembali pada layar monitor.

Berikut adalah **Buku Bacaan Bab 4**, **Knowledge Based**, dan **Tugas Mandiri/Asesmen Sumatif** yang telah dirancang khusus secara formal dan akademis untuk Anda sekalian yang menempuh kompetensi keahlian **Teknik Sepeda Motor (TSM)**, **Teknik Audio Video (TAV)**, maupun **Tata Busana (TB)**.

---

# BAB 4: ALGORITMA DAN PEMROGRAMAN – MEMBUAT PROGRAM PYTHON SEDERHANA MENGGUNAKAN INPUT, OUTPUT, DAN KOMENTAR

### A. Pendahuluan: Mengapa Program Interaktif Penting di Dunia SMK?

Dalam era industri modern yang berbasis digitalisasi, perangkat di bengkel otomotif, laboratorium elektronika, maupun studio mode tidak lagi bekerja secara manual murni.

* Pada jurusan **Teknik Sepeda Motor (TSM)**, sistem komputerisasi pada alat diagnosis (*scanner* OBD) memerlukan antarmuka teks untuk meminta mekanik memasukkan tipe motor sebelum membaca data kerusakan mesin.
* Pada jurusan **Teknik Audio Video (TAV)**, perangkat lunak generator frekuensi membutuhkan input angka dari teknisi untuk mengkalibrasi impedansi *speaker* dan menampilkan grafik gelombang keluaran.
* Pada jurusan **Tata Busana (TB)**, program komputer pada mesin jahit digital atau perangkat lunak pembuat pola (*digital pattern drafting*) memerlukan input ukuran tubuh pelanggan sebelum memotong bahan kain secara otomatis.

Semua sistem tersebut bekerja berdasarkan prinsip dasar pemrograman Python yang akan kita pelajari hari ini, yaitu: menerima masukan (*input*), menampilkan hasil (*output*), mendokumentasikan alur dengan komentar, dan mendeteksi kesalahan penulisan kode (*syntax error*).

---

### B. Materi Konseptual

#### 1. Fungsi `print()` sebagai Perintah Keluaran (*Output*)

Fungsi `print()` merupakan fungsi bawaan (*built-in function*) dalam bahasa pemrograman Python yang bertugas untuk menampilkan data, informasi, atau teks ke perangkat standar keluaran, yaitu layar monitor Anda.

**Aturan Penulisan (Sintaks):**
Teks yang ingin ditampilkan harus diletakkan di dalam tanda kurung `()` dan wajib diapit oleh sepasang tanda kutip ganda (`"..."`) atau tanda kutip tunggal (`'...'`).

```python
print("Selamat Datang di Laboratorium Koding!")

```

#### 2. Fungsi `input()` untuk Menerima Masukan (*Input*)

Sebuah program akan menjadi sangat dinamis apabila mampu menerima data secara langsung dari pengguna (*user*). Fungsi `input()` digunakan untuk menghentikan sementara jalannya eksekusi program, memunculkan teks panduan di terminal, dan menunggu hingga pengguna mengetikkan data lalu menekan tombol *Enter*.

**Aturan Penulisan (Sintaks):**
Data yang dimasukkan melalui fungsi `input()` secara otomatis akan dibaca sebagai tipe data teks (*string*).

```python
nama = input("Masukkan nama Anda: ")

```

*Catatan: Kata `nama` di atas bertindak sebagai kontainer atau variabel tempat menampung data teks yang Anda ketikkan.*

#### 3. Fungsi Komentar (`#`) untuk Dokumentasi Program

Komentar adalah baris kode yang ditulis khusus untuk dibaca oleh manusia (pemrogram atau sesama rekan kerja) dan akan sepenuhnya diabaikan oleh *interpreter* Python saat program dijalankan. Komentar ditandai dengan simbol pagar (`#`).

**Manfaat Komentar:**

* Menjelaskan tujuan dari suatu baris kode agar tidak lupa.
* Mempermudah kolaborasi kerja tim di industri (misalnya sesama mekanik di bengkel atau desainer di konfeksi saat mengembangkan aplikasi bersama).

```python
# Program ini dibuat oleh Budi untuk mencatat data pelanggan
print("Sistem Aktif")

```

#### 4. Kesalahan Sintaks (*Syntax Error*)

*Syntax Error* atau kesalahan sintaks terjadi ketika kode program yang Anda tulis melanggar aturan tata bahasa baku yang ditetapkan oleh Python. Jika terdapat satu saja kesalahan sintaks, *interpreter* Python tidak akan mampu menerjemahkan instruksi, dan program akan macet total sebelum sempat dijalankan.

**Penyebab Umum *Syntax Error* bagi Pemula:**

* **Kurung tidak lengkap:** Membuka tanda kurung tetapi lupa menutupnya. Contoh: `print("Halo"`
* **Tanda kutip tidak berpasangan:** Lupa memberikan tanda kutip penutup pada string. Contoh: `print("Halo)`
* **Salah menulis nama fungsi (*Typo*):** Menuliskan perintah yang tidak dikenal komputer. Contoh: `prin("Selamat Pagi")`

---

### C. Materi Prosedural: Alur Kerja Eksekusi dan Perbaikan Kesalahan (*Debugging*)

Untuk membangun program terstruktur yang terbebas dari kesalahan sintaks, terapkanlah langkah-langkah baku di bawah ini di laboratorium komputer sekolah:

1. **Inisialisasi Lingkungan:** Buka perangkat lunak *Integrated Development Environment* (IDE) Python yang tersedia di komputer Anda, seperti **Thonny** atau **Visual Studio Code**.
2. **Manajemen Berkas:** Buatlah sebuah file baru, lalu segera simpan berkas tersebut dengan memberikan nama berakhiran ekstensi `.py` (Contoh: `latihan_koding.py`).
3. **Dokumentasi Awal:** Gunakan karakter komentar (`#`) pada baris pertama untuk menuliskan identitas Anda serta tujuan pembuatan program.
4. **Kodifikasi Sekuensial:** Ketikkan baris perintah Python secara berurutan (*sequence*) dari atas ke bawah.
5. **Eksekusi Program:** Jalankan program dengan menekan tombol **Run** (atau tombol F5 pada keyboard).
6. **Perbaikan Kesalahan (*Debugging*):** Amati bagian terminal. Apabila muncul pesan teks berwarna merah bertuliskan *SyntaxError*, jangan panik. Baca nomor baris yang ditunjukkan oleh pesan kesalahan tersebut, periksa letak tanda kurung atau kutip Anda, perbaiki kesalahannya, lalu jalankan kembali program hingga berhasil.

---

### D. Studi Kasus Kontekstual Berdasarkan Jurusan

Perhatikan bagaimana struktur alur sekuens (*sequence*) menggabungkan fungsi masukan, keluaran, dan komentar di bawah ini sesuai dengan bidang keahlian Anda:

#### 1. Jurusan Teknik Sepeda Motor (TSM): Sistem Registrasi Servis Motor

Program ini digunakan oleh bagian *front desk* bengkel untuk mencatat identitas pemilik kendaraan dan keluhan kerusakan awal sepeda motor sebelum ditangani oleh mekanik.

* **Kode Program Standar (Benar):**

```python
# Program Registrasi Pelanggan Bengkel TSM
print("--- SISTEM INFORMASI BENGKEL SMK OTO ---")

# Meminta input dari pemilik motor
nama_pemilik = input("Masukkan nama pemilik sepeda motor: ")
keluhan_mesin = input("Masukkan keluhan utama pada motor Anda: ")

# Menampilkan output ringkasan data
print("Data Berhasil Disimpan!")
print("Pelanggan atas nama", nama_pemilik, "mengalami kendala:", keluhan_mesin)

```

* **Contoh Kasus *Syntax Error* (Salah):**

```python
print("--- SISTEM INFORMASI BENGKEL SMK OTO ---
# Galat: SyntaxError: unterminated string literal (Karena tanda kutip ganda penutup hilang)

```

#### 2. Jurusan Teknik Audio Video (TAV): Antarmuka Uji Coba Perangkat Audio

Program ini berfungsi untuk mengatur nama perangkat elektronika audio yang sedang diuji pada meja praktikum lab dan menampilkan status kesiapan kalibrasi frekuensi sinyal.

* **Kode Program Standar (Benar):**

```python
# Program Pengujian Perangkat Audio Lab TAV
print("=== APLIKASI AUDIO FREQUENCY TESTER ===")

# Meminta input spesifikasi alat yang diuji
nama_alat = input("Masukkan nama perangkat audio (misal: Amplifier): ")
print("Memulai kalibrasi sistem untuk perangkat...")

# Menampilkan keluaran status siap uji
print("Perangkat", nama_alat, "siap dilakukan pengujian respon frekuensi.")

```

* **Contoh Kasus *Syntax Error* (Salah):**

```python
nama_alat = input"Masukkan nama perangkat audio: "
# Galat: SyntaxError: invalid syntax (Karena fungsi input tidak dilengkapi tanda kurung buka dan tutup)

```

#### 3. Jurusan Tata Busana (TB): Sistem Pencatatan Ukuran Antropometri Pelanggan

Program ini membantu desainer atau penjahit di studio busana untuk mendata pelanggan baru dan merekam ukuran lingkar dada sebagai variabel acuan pembuatan pola baju kerja.

* **Kode Program Standar (Benar):**

```python
# Program Pencatatan Ukuran Pola Busana
print("--- DIGITAL FASHION PATTERN STUDIO ---")

# Meminta input nama pelanggan dan detail ukuran tubuh
nama_pelanggan = input("Masukkan nama pelanggan busana: ")
lingkar_dada = input("Masukkan ukuran lingkar dada pelanggan (cm): ")

# Menampilkan kembali data untuk konfirmasi pemotongan pola
print("--- Ringkasan Ukuran Pembuatan Pola ---")
print("Nama Pelanggan:", nama_pelanggan)
print("Ukuran Lingkar Dada:", lingkar_dada, "cm")

```

* **Contoh Kasus *Syntax Error* (Salah):**

```python
print("Nama Pelanggan:", nama_pelanggan
# Galat: SyntaxError: unexpected EOF while parsing (Karena lupa menuliskan tanda kurung penutup ")" di akhir perintah print)

```

---

### E. Rangkuman

1. Bahasa pemrograman Python mengeksekusi instruksi secara **berurutan (*sequence*)** dari baris paling atas hingga baris paling bawah.
2. Fungsi `print()` berperan krusial dalam menyajikan informasi penting dari komputer agar dapat dibaca oleh pengguna melalui **layar monitor**.
3. Fungsi `input()` memberikan kemampuan interaktif pada program untuk **menangkap data tekstual** langsung dari keyboard pengguna saat program berjalan.
4. Komentar yang diawali simbol pagar (`#`) sangat penting untuk **dokumentasi teknis** kode agar program mudah dirawat di masa depan.
5. Menghindari dan mampu memperbaiki **kesalahan sintaks (*syntax error*)** adalah keterampilan dasar paling mendasar yang wajib dikuasai oleh seorang pemrogram terampil sebelum melangkah ke materi variabel dan tipe data.

---

# KNOWLEDGE BASED (Bank Pengetahuan)

* **Output (Keluaran):** Data, teks, atau informasi hasil pemrosesan komputer yang dikeluarkan ke perangkat luar (seperti layar monitor) melalui fungsi perintah tertentu.
* **Input (Masukan):** Data atau nilai mentah yang dimasukkan dari luar sistem ke dalam program komputer melalui perangkat input (seperti keyboard).
* **Komentar (*Comment*):** Catatan atau keterangan tertulis di dalam baris kode program yang sengaja tidak dieksekusi oleh komputer, berfungsi penuh sebagai panduan bagi pembaca kode manusia.
* **Sequence (Urutan):** Struktur kontrol paling mendasar dalam pemrograman di mana setiap baris kode dieksekusi secara berurutan satu demi satu, tanpa ada lompatan atau percabangan.
* **Syntax Error (Galat Sintaks):** Jenis kesalahan pemrograman yang terjadi akibat penulisan simbol atau instruksi kode yang tidak sesuai dengan kaidah aturan tata bahasa pemrograman yang berlaku.
* **Debugging:** Rangkaian proses sistematis untuk melacak, mengidentifikasi akar penyebab, dan memperbaiki kesalahan (*error/bug*) yang ada di dalam program komputer agar dapat berjalan dengan normal.

---

# TUGAS MANDIRI / ASESMEN SUMATIF (Tugas Individu)

**Petunjuk Tugas:**
Buatlah sebuah program Python sederhana yang bersifat interaktif menggunakan IDE komputer Anda masing-masing, dengan mengikuti spesifikasi ketentuan mutlak berikut ini:

1. **Struktur Kode Program:**
* Wajib menuliskan minimal satu baris **komentar (`#`)** di bagian paling atas program untuk menerangkan Nama Lengkap, Kelas, Jurusan, dan Judul Program Anda.
* Gunakan fungsi **`print()`** untuk memunculkan kalimat ucapan selamat datang di awal jalannya program.
* Gunakan fungsi **`input()`** untuk meminta pengguna memasukkan nama lengkap mereka ke dalam program.
* Gunakan kembali fungsi **`print()`** di baris akhir untuk menampilkan teks salam gabungan yang menyapa kembali nama pengguna yang telah dimasukkan tadi.


2. **Kualitas Teknis:**
* Seluruh baris kode program harus disusun secara berurutan (*sequence*) yang logis.
* Program harus dapat dijalankan secara lancar dan **100% terbebas dari kesalahan sintaks (*syntax error*)** (tidak memunculkan pesan teks merah di terminal).



**Contoh Tampilan Operasional yang Benar pada Terminal:**
Apabila program dijalankan dan pengguna memasukkan nama "Andi", maka terminal harus menampilkan output terstruktur seperti berikut:

```text
=== PROGRAM PERKENALAN INTERAKTIF ===
Masukkan nama Anda: Andi
Selamat Datang, Andi! Program Python Anda berhasil berjalan.

```

**Prosedur Penilaian:**

* Jalankan (*Run*) program Anda di komputer laboratorium.
* Pastikan program menerima input nama dengan lancar dan tidak mengeluarkan pesan kesalahan (*SyntaxError*) berwarna merah di terminal.
* Jika eksekusi program telah berhasil dan memunculkan output yang tepat, biarkan terminal tetap terbuka dan laporkan hasil layar monitor Anda kepada guru pengampu untuk dilakukan penilaian rubrik.

---

# H. RUBRIK PENILAIAN

| Aspek | Skor 1 | Skor 2 | Skor 3 | Skor 4 |
| --- | --- | --- | --- | --- |
| **Penulisan Sintaks Python** | Struktur penulisan kode kurang tepat dan banyak simbol salah. | Struktur penulisan kode cukup tepat, terdapat sedikit ketidaksesuaian aturan baku. | Struktur penulisan kode tepat sesuai aturan sintaks bahasa Python. | Struktur penulisan kode sangat tepat, bersih, dan mengikuti standar industri. |
| **Penggunaan `print()` dan `input()**` | Penggunaan fungsi *input* dan *output* kurang tepat atau tertukar fungsinya. | Penggunaan fungsi cukup tepat namun penempatan argumen di dalamnya kurang rapi. | Penggunaan fungsi *input* dan *output* dilakukan secara tepat untuk interaksi. | Penggunaan fungsi sangat tepat dengan variasi penggabungan teks keluaran yang sangat baik. |
| **Program Berjalan** | Program belum berhasil dijalankan akibat tertahan galat kritis. | Program sebagian berhasil berjalan, namun terhenti di tengah alur proses. | Program berhasil dijalankan penuh secara runtut dari atas sampai bawah. | Program berjalan sangat baik, responsif, dan memberikan performa keluaran yang optimal. |
| **Perbaikan Kesalahan Sintaks** | Belum mampu mengidentifikasi maupun memperbaiki adanya kesalahan sintaks. | Cukup mampu mengidentifikasi kesalahan, namun butuh panduan guru untuk memperbaiki. | Mampu mengidentifikasi letak kesalahan sintaks secara mandiri dan memperbaikinya. | Sangat mampu melacak kesalahan dengan cepat dan memberikan solusi perbaikan kode secara akurat. |
| **Presentasi Hasil** | Penjelasan alur program kurang jelas dan siswa pasif saat ditanya. | Penjelasan alur program cukup jelas namun istilah akademis kurang digunakan. | Penjelasan alur program disampaikan secara jelas, runtun, dan mudah dipahami. | Penjelasan alur program disampaikan secara sangat jelas, percaya diri, serta menggunakan istilah akademis yang tepat. |

---

# I. PENGAYAAN DAN REMEDIAL

### 1. Pengayaan

Bagi siswa yang programnya berhasil berjalan tanpa kesalahan pada percobaan pertama, kembangkan program Anda agar mampu **meminta lebih dari satu masukan**. Tambahkan input baru untuk mendata informasi "Asal Sekolah". Kemudian, tampilkan seluruh informasi gabungan tersebut secara rapi pada baris-baris terpisah menggunakan beberapa variasi fungsi `print()`, serta lengkapi dengan komentar penjelas di setiap blok kode barunya.

### 2. Remedial

Bagi siswa yang masih mengalami kendala atau mengalami kegagalan *SyntaxError*, silakan salin contoh kode acuan standar di bawah ini secara bertahap ke dalam editor baru:

```python
# Program Acuan Remedial
print("Selamat Datang")
nama = input("Masukkan nama Anda: ")
print("Halo,", nama)

```

Periksa kembali kesesuaian letak tanda kurung buka-tutup dan keaslian simbol tanda kutip ganda yang Anda ketikkan. Jalankan ulang program secara perlahan didampingi oleh guru pengampu hingga tidak ada pesan galat yang tersisa.
