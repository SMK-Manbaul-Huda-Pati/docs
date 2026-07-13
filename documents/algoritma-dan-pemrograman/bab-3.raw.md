Selamat pagi/siang siswa-siswi Kelas X SMK yang inovatif, tekun, dan siap menguasai teknologi masa depan!

Selamat bertemu kembali dalam mata pelajaran **Koding dan Kecerdasan Artifisial**. Pada Bab 1 dan Bab 2, kalian telah mempelajari bagaimana cara berpikir runtut menggunakan algoritma serta memahami struktur logika sekuens, percabangan, dan perulangan. Kini saatnya kita merealisasikan rancangan logika tersebut ke dalam bahasa pemrograman yang sesungguhnya!

Pada **Bab 3: Algoritma dan Pemrograman – Mengenal Lingkungan Pemrograman Python**, kita akan bertransisi dari konsep di atas kertas menuju penulisan baris teks pemrograman (*text-based programming*). Kalian akan berkenalan dengan **Python**, sebuah bahasa pemrograman paling populer di dunia industri saat ini yang menjadi fondasi utama teknologi kecerdasan artifisial (A.I.), otomatisasi mesin, dan pengolahan data.

Berikut adalah **Buku Bacaan Bab 3**, **Knowledge Based**, dan **Tugas Individu (Asesmen Sumatif)** yang dirancang secara formal, akademis, dan kontekstual untuk jurusan **Teknik Sepeda Motor (TSM)**, **Teknik Audio Video (TAV)**, dan **Tata Busana (TB)**.

---

# **BAB 3: ALGORITMA DAN PEMROGRAMAN – MENGENAL LINGKUNGAN PEMROGRAMAN PYTHON**

### **A. Pendahuluan: Menjembatani Logika Manusia dengan Perangkat Digital**

Bagaimana cara kita memberikan instruksi kepada komputer, modul kontrol mesin motor, perangkat audio digital, atau mesin jahit pintar agar mereka bekerja sesuai perintah kita? Komputer tidak memahami bahasa manusia. Oleh karena itu, kita memerlukan bahasa perantara yang disebut bahasa pemrograman.

**Python** dipilih sebagai langkah awal kalian karena bahasanya sangat bersih, ringkas, dan menggunakan kosakata bahasa Inggris yang intuitif. Melalui bab ini, kalian tidak hanya belajar menulis kode, tetapi juga belajar mengoperasikan ekosistem kerja seorang pemrogram (*programmer*), mulai dari membuat berkas, mengedit baris kode, hingga menjalankan dan membaca hasil keluarannya pada terminal komputer.

---

### **B. Materi Konseptual**

#### **1. Pengertian Bahasa Pemrograman Python**

Python adalah bahasa pemrograman tingkat tinggi (*high-level programming language*) yang dirancang dengan fokus pada keterbacaan kode. Kata "tingkat tinggi" berarti sintaks atau aturan penulisan Python sangat dekat dengan bahasa manusia, sehingga mudah dipelajari oleh pemula namun sangat andal untuk digunakan oleh profesional.

Di dunia industri, Python digunakan secara masif untuk:

* **Kecerdasan Artifisial (A.I.) dan Machine Learning:** Mengatur otak komputer agar bisa berpikir cerdas.
* **Otomatisasi Sistem:** Membuat skrip otomatis untuk mengontrol perangkat keras (*hardware*).
* **Pengembangan Aplikasi web:** Membangun bagian belakang (*backend*) sistem informasi.

#### **2. Mengenal Lingkungan Pengembangan (IDE)**

Untuk menulis program Python, kita memerlukan perangkat lunak khusus yang disebut **IDE (Integrated Development Environment)** atau Lingkungan Pengembangan Terintegrasi. IDE ibarat sebuah bengkel atau studio lengkap yang menyediakan seluruh peralatan untuk membuat program di satu tempat.
Beberapa perangkat lunak yang sering digunakan untuk mengeksekusi Python antara lain:

* **Python Interpreter:** Mesin utama yang menerjemahkan kode teks Python menjadi bahasa mesin yang dipahami oleh prosesor.
* **Thonny IDE:** Perangkat lunak editor yang sangat ringan dan ramah untuk pemula di sekolah.
* **Visual Studio Code (VS Code):** Editor kode standar industri modern yang memiliki fitur lengkap untuk proyek berskala besar.

#### **3. Bagian-Bagian Utama Lingkungan Pemrograman Python**

Ketika kalian membuka IDE (seperti Thonny atau VS Code), kalian akan melihat beberapa area utama:

* **Explorer / File Manager:** Bagian untuk mengatur, membuat, dan melihat daftar berkas (*file*) program di dalam komputer.
* **Code Editor:** Area halaman putih/gelap utama tempat kita menuliskan baris-baris perintah Python.
* **Terminal / Console:** Jendela tempat komputer menampilkan hasil keluaran (*output*) dari program yang kita jalankan, atau menampilkan pesan kesalahan (*error*) jika penulisan kode kita keliru.
* **Tombol Run (Ikon Segitiga Hijau):** Tombol kendali untuk memerintahkan komputer segera mengeksekusi dan menjalankan seluruh instruksi di dalam editor kode.

#### **4. Sintaks Dasar Python**

* **Fungsi `print()`:** Instruksi bawaan Python yang berfungsi untuk menampilkan informasi berupa teks atau angka ke layar terminal.
* **Tanda Kutip (`" "` atau `' '`):** Digunakan untuk mengapit teks (dalam ilmu komputer disebut *String*) di dalam fungsi print agar komputer tahu bahwa objek tersebut adalah teks biasa, bukan sebuah variabel atau perintah sistem.
* **Komentar (`#`):** Karakter pagar digunakan untuk menulis catatan kaki di dalam kode. Komputer akan mengabaikan baris yang diawali dengan tanda `#` saat program dijalankan. Komentar berfungsi membantu pemrogram memberikan penjelasan pada kodenya agar mudah dibaca orang lain.

---

### **C. Materi Prosedural: Alur Kerja Pembuatan Program Python**

Proses mengeksekusi alur sekuens (*sequence*) pada Python wajib mengikuti prosedur terstruktur berikut:

```
[Buka IDE] ──> [Buat Berkas Baru & Simpan .py] ──> [Tulis Kode] ──> [Klik Run] ──> [Amati Output Terminal]

```

1. **Membuka Perangkat Lunak:** Jalankan aplikasi VS Code atau Thonny IDE pada komputer laboratorium.
2. **Membuat dan Menyimpan Berkas:** Buat dokumen baru (*New File*). Langkah krusial berikutnya adalah menyimpan berkas tersebut dengan ekstensi **`.py`** (misalnya: `latihan1.py`). Ekstensi `.py` memberi tahu komputer bahwa berkas ini berisi instruksi bahasa Python.
3. **Menulis Instruksi:** Ketik perintah pada editor kode baris demi baris secara berurutan dari atas ke bawah.
4. **Mengeksekusi Program:** Klik tombol **Run** pada panel kendali atas IDE.
5. **Evaluasi Hasil:** Lihat ke jendela terminal di bagian bawah. Jika muncul teks sesuai perintah, program berhasil. Jika muncul teks merah bertuliskan *SyntaxError*, periksa kembali penulisan tanda kurung atau tanda kutip pada kode kalian.

---

### **D. Studi Kasus Kontekstual Penerapan Berdasarkan Jurusan**

Untuk memahami bagaimana komputer mengeksekusi teks perintah dari baris pertama hingga akhir secara berurutan (*sequence*), perhatikan contoh simulasi program di layar terminal monitor komputer praktikum berdasarkan bidang keahlian kalian:

#### **1. Jurusan Teknik Sepeda Motor (TSM)**

*Siswa membuat program simulasi laporan teks untuk membaca kondisi sistem elektronik injeksi motor matic.*

* **Kode pada Editor:**
```python
# Program Diagnosis Sistem EFI Motor Matic
print("--- DIAGNOSIS ENGINE CONTROL UNIT ---")
print("Membaca data sensor...")
print("Tekanan Bahan Bakar: 294 kPa (NORMAL)")
print("Suhu Mesin: 85 Derajat Celcius (STABIL)")

```


* **Keluaran pada Terminal:**
```text
--- DIAGNOSIS ENGINE CONTROL UNIT ---
Membaca data sensor...
Tekanan Bahan Bakar: 294 kPa (NORMAL)
Suhu Mesin: 85 Derajat Celcius (STABIL)

```



#### **2. Jurusan Teknik Audio Video (TAV)**

*Siswa membuat program teks untuk menampilkan menu pengaturan pada perangkat display osiloskop atau penguat suara.*

* **Kode pada Editor:**
```python
# Program Identifikasi Sinyal Audio Generator
print("=====================================")
print("SISTEM KALIBRASI FREKUENSI AUDIO")
print("=====================================")
print("Sinyal Input: Gelombang Sinus")
print("Frekuensi Resonansi: 1000 Hz")

```


* **Keluaran pada Terminal:**
```text
=====================================
SISTEM KALIBRASI FREKUENSI AUDIO
=====================================
Sinyal Input: Gelombang Sinus
Frekuensi Resonansi: 1000 Hz

```



#### **3. Jurusan Tata Busana (TB)**

*Siswa membuat program lembar digital untuk mencatat spesifikasi ukuran busana pesanan pelanggan.*

* **Kode pada Editor:**
```python
# Program Database Ukuran Pelanggan Busana Kerja
print("--- DATA SHEET DESAINER BUSANA ---")
print("Nama Pelanggan: Amanda Kirana")
print("Lingkar Dada   : 92 cm")
print("Panjang Lengan : 55 cm")
print("Status Pola    : Siap Gunting")

```


* **Keluaran pada Terminal:**
```text
--- DATA SHEET DESAINER BUSANA ---
Nama Pelanggan: Amanda Kirana
Lingkar Dada   : 92 cm
Panjang Lengan : 55 cm
Status Pola    : Siap Gunting

```



---

### **E. Rangkuman**

Python adalah bahasa pemrograman berbasis teks tingkat tinggi yang menggunakan sintaksis sederhana dan lugas. Menulis kode Python membutuhkan lingkungan kerja berupa IDE yang menyediakan editor kode sebagai tempat menulis instruksi, interpreter untuk menerjemahkan perintah, dan terminal untuk menampilkan hasil akhir program. Setiap baris instruksi di dalam file berakhiran `.py` dijalankan secara berurutan dari atas ke bawah (*sequence*), sehingga ketelitian urutan penulisan kata kunci dan simbol sangat menentukan keberhasilan jalannya sebuah program.

---

# **KNOWLEDGE BASED (Bank Pengetahuan)**

* **Python:** Bahasa pemrograman tingkat tinggi berbasis teks yang populer, mudah dibaca, dan digunakan secara luas di bidang kecerdasan artifisial.
* **IDE (Integrated Development Environment):** Perangkat lunak aplikasi terpadu yang menggabungkan alat editor kode, compiler/interpreter, dan terminal untuk mempermudah aktivitas pemrograman.
* **Sintaks (Syntax):** Aturan penulisan kata kunci, simbol, dan tata bahasa baku yang wajib dipenuhi agar program komputer dapat diproses oleh interpreter tanpa memicu kesalahan.
* **Syntax Error:** Pesan kesalahan yang muncul di terminal akibat adanya pelanggaran aturan penulisan kode, seperti hilangnya tanda kurung tutup atau tanda kutip.
* **Terminal / Console:** Bagian antarmuka teks pada IDE yang bertugas menampilkan hasil eksekusi program atau keluaran dari fungsi perintah komputer.
* **String:** Jenis tipe data di komputer yang terdiri dari kumpulan karakter teks (huruf, angka, atau simbol) yang dalam penulisannya wajib diapit oleh tanda kutip.
* **Ekstensi .py:** Format penamaan akhir sebuah berkas digital yang menandakan bahwa berkas tersebut berisi baris kode instruksi bahasa Python.

---

# **TUGAS INDIVIDU / ASESMEN SUMATIF**

**Petunjuk Pelaksanaan Tugas:**

1. Nyalakan komputer kalian di laboratorium koding, buka aplikasi IDE yang tersedia (Thonny IDE atau Visual Studio Code).
2. Kerjakan tugas ini secara mandiri dan penuh konsentrasi. Gunakan kemampuan bernalar kritis kalian untuk memastikan tidak ada kesalahan penulisan simbol (*syntax error*).

**Instruksi Soal Proyek Sederhana:**
Buatlah sebuah program Python pertama kalian yang menerapkan urutan instruksi sekuens (*sequence*) dengan memenuhi ketentuan spesifik berikut:

1. Buat berkas baru pada IDE dan simpan dengan nama format: `nama_kalian_bab3.py` (pastikan menggunakan akhiran ekstensi `.py`).
2. Program kalian wajib menampilkan **minimal tiga (3) baris teks** di layar terminal menggunakan fungsi bawaan `print()`.
3. Spesifikasi isi teks pada setiap baris ditentukan sebagai berikut:
* **Baris Pertama:** Menampilkan teks sapaan resmi, contoh: `"Halo Dunia!"` atau `"Selamat Pagi Guru!"`.
* **Baris Kedua:** Menampilkan identitas kalian dengan struktur kalimat: `"Nama saya [Tulis Nama Lengkap Kalian]."`
* **Baris Ketiga:** Wajib menampilkan kalimat persis seperti berikut: `"Saya sedang belajar Python."`


4. Jalankan (*Run*) program tersebut hingga berhasil menampilkan hasil teks secara berurutan di terminal tanpa memunculkan pesan kesalahan (*error*).

**Contoh Tampilan Hasil Akhir yang Benar di Terminal:**

```text
Selamat Pagi Guru!
Nama saya Ahmad Dani.
Saya sedang belajar Python.

```

*Jika program telah berjalan sukses, pertahankan tampilan layar monitor kalian dan tunjukkan hasilnya secara langsung kepada guru pengampu di depan meja praktikum untuk pengambilan nilai asesmen individu kalian. Selamat mencoba dan mulailah mengetik kode pertama kalian!*
