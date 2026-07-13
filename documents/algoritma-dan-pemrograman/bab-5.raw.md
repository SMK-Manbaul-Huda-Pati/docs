Selamat pagi/siang siswa-siswi Kelas X SMK yang hebat!

Kita bertemu kembali dalam mata pelajaran **Koding dan Kecerdasan Artifisial**. Pada Bab 4, kalian telah berhasil menguasai cara berinteraksi dengan komputer menggunakan fungsi masukan (`input()`) dan keluaran (`print()`) secara berurutan (*sequence*). Kini, saatnya kita menaiki anak tangga yang lebih tinggi pada **Bab 5**.

Komputer akan terlihat benar-benar cerdas bukan karena ia mampu menghitung dengan cepat, melainkan karena ia mampu **mengambil keputusan** secara mandiri dan **melakukan pekerjaan yang berulang** tanpa mengenal lelah. Kemampuan inilah yang disebut dengan **Struktur Kontrol**.

Berikut adalah **Buku Bacaan Bab 5**, **Knowledge Based**, dan **Tugas Mandiri/Asesmen Sumatif** yang disusun secara formal, akademis, dan kontekstual untuk kompetensi keahlian **Teknik Sepeda Motor (TSM)**, **Teknik Audio Video (TAV)**, dan **Tata Busana (TB)**.

---

# BAB 5: ALGORITMA DAN PEMROGRAMAN – STRUKTUR PERCABANGAN (`if`) DAN PERULANGAN (`for`) PADA PYTHON

### A. Pendahuluan: Mengapa Program Membutuhkan Kendali Otomatis di Dunia SMK?

Dalam implementasi industri modern—seperti konsep *Industrial Internet of Things* (IIoT) dan otomasi manufaktur—program tidak hanya berjalan lurus dari atas ke bawah. Program harus mampu beradaptasi terhadap perubahan kondisi fisik di lapangan.

* Pada **Teknik Sepeda Motor (TSM)**: Sistem *Electronic Control Unit* (ECU) pada motor injeksi terus-menerus membaca sensor suhu mesin. **Jika** suhu mesin melebihi 100°C, maka ECU akan mengambil keputusan untuk menyalakan lampu indikator *overheat* pada *dashboard*. Selain itu, mekanik sering kali harus melakukan pengetesan pengapian busi secara **berulang** untuk memastikan kestabilan komponen elektrikal.
* Pada **Teknik Audio Video (TAV)**: Perangkat proteksi pada *Power Amplifier* modern akan memantau tegangan keluaran. **Jika** tegangan melebihi batas aman (terjadi korsleting), relay akan memutus arus ke *speaker* secara instan demi mencegah kerusakan total. Dalam proses pengujian, teknisi juga menggunakan alat ukur yang memindai frekuensi suara secara **berulang-ulang** dari 20 Hz hingga 20 kHz untuk mendapatkan grafik respon audio yang akurat.
* Pada **Tata Busana (TB)**: Pada mesin bordir komputer atau mesin potong laser digital, mesin harus mendeteksi batas koordinat kain. **Jika** jarum berada di luar area pola, mesin wajib berhenti. Selanjutnya, proses pembentukan motif hiasan pinggiran kain (*frills* atau *lace*) dilakukan dengan melakukan jahitan motif yang sama secara **berulang kali** di sepanjang kain sepanjang beberapa meter.

---

### B. Materi Konseptual

#### 1. Struktur Percabangan (`if`)

Struktur percabangan adalah penentuan alur eksekusi kode program berdasarkan pemenuhan suatu kondisi logis (kondisi Boolean yang bernilai benar/*True* atau salah/*False*). Di dalam bahasa Python, perintah `if` bertindak sebagai gerbang logika.

**Aturan Penulisan Sintaks dan Indentasi:**
Python memiliki karakteristik unik yang sangat ketat mengenai **Indentasi** (pergeseran teks ke kanan sebanyak 4 spasi atau 1 tombol *Tab*). Blok kode yang menjorok ke dalam menandakan bahwa baris tersebut merupakan bagian yang hanya dieksekusi **jika** kondisi di atasnya terpenuhi.

```python
# Contoh Sintaks Dasar
if kondisi_logis:
    # Blok kode yang dijalankan jika kondisi True

```

Apabila kita ingin memberikan alternatif keputusan jika kondisi tidak terpenuhi, kita dapat menambahkan perintah `else`.

```python
nilai = int(input("Masukkan nilai produktif SMK: "))

if nilai >= 75:
    print("Status: Lulus Kompetensi")
else:
    print("Status: Belum Lulus Kompetensi")

```

#### 2. Struktur Perulangan (`for`)

Struktur perulangan (*looping*) digunakan untuk mengeksekusi satu atau beberapa baris instruksi secara berulang kali tanpa perlu menulis ulang baris kode tersebut. Hal ini meningkatkan efisiensi penulisan algoritma secara signifikan.

Dalam Python, perulangan `for` umumnya dikombinasikan dengan fungsi `range()` untuk menentukan batasan berapa kali suatu proses harus diulang.

**Aturan Penulisan Sintaks:**

```python
# Mengulang sebanyak 5 kali (dimulai dari indeks 0 sampai 4)
for i in range(5):
    print("Saya belajar koding dengan giat.")

```

*Catatan: Variabel `i` di atas berfungsi sebagai pencacah (iterator) yang melacak urutan perulangan yang sedang berlangsung.*

#### 3. Manfaat Struktur Kontrol bagi Pemrograman

* **Efisiensi Kode:** Mengeliminasi penulisan baris kode yang redundan (berulang-ulang).
* **Logika Adaptif:** Membuat program mampu merespons masukan pengguna secara cerdas dan kontekstual.
* **Kemudahan Pemeliharaan:** Mempermudah pencarian sumber kesalahan (*debugging*) karena struktur program menjadi ringkas.

---

### C. Materi Prosedural: Langkah Kerja Praktikum di Laboratorium

Untuk mempraktikkan struktur kontrol ini, ikuti langkah-langkah baku berikut:

1. **Aktivasi IDE:** Jalankan aplikasi editor Python (Thonny IDE atau Visual Studio Code) di komputer Anda.
2. **Pembuatan Berkas:** Buat file baru, ketikkan identitas dan dokumentasi menggunakan komentar (`#`), lalu simpan dengan nama `struktur_kontrol.py`.
3. **Implementasi Percabangan:** Tuliskan struktur logika pengujian nilai dengan operator perbandingan (seperti `>=`, `<=`, `==`, atau `!=`). Pastikan tanda titik dua (`:`) telah ditulis di akhir pernyataan `if` maupun `else`.
4. **Implementasi Perulangan:** Tambahkan fungsi `for` beserta parameter `range()` yang diinginkan di bawah baris percabangan.
5. **Pengecekan Indentasi:** Periksa kembali dengan teliti apakah blok instruksi di bawah `if` dan `for` sudah menjorok ke kanan. Kesalahan indentasi akan memicu *IndentationError*.
6. **Eksekusi dan Pengujian (*Testing*):** Tekan tombol **Run** dan masukkan data uji (data di atas batas minimum dan di bawah batas minimum) untuk memastikan logika program berjalan 100% valid.

---

### D. Studi Kasus Kontekstual Berdasarkan Jurusan

#### 1. Jurusan Teknik Sepeda Motor (TSM): Program Evaluasi Suhu Mesin

Program ini mensimulasikan alat diagnosis yang membaca suhu mesin dari sensor dan mendeteksi kebutuhan siklus pembilasan oli radiator.

```python
# Program Pemantauan Mesin Motor - Jurusan TSM
print("--- SISTEM MONITORING ECU ENGINE ---")

# 1. Implementasi Percabangan (if-else)
suhu = int(input("Masukkan input suhu mesin saat ini (°C): "))
if suhu >= 100:
    print("PERINGATAN: Mesin Overheat! Aktifkan Kipas Pendingin.")
else:
    print("Kondisi Aman: Suhu mesin dalam batas normal.")

# 2. Implementasi Perulangan (for)
print("\nMelakukan 3 kali pembilasan injektor otomatis:")
for x in range(3):
    print("Siklus Pembilasan ke-", x + 1, "Selesai.")

```

#### 2. Jurusan Teknik Audio Video (TAV): Program Pemfilteran Tegangan Proteksi

Program ini digunakan untuk menentukan status keamanan tegangan listrik pada perangkat penguat suara (*amplifier*) dan melakukan pemindaian saluran frekuensi.

```python
# Program Sistem Proteksi Audio - Jurusan TAV
print("=== AUDIO PROTECTION & FREQUENCY SCANNER ===")

# 1. Implementasi Percabangan (if-else)
tegangan = float(input("Masukkan tegangan output speaker (Volt): "))
if tegangan > 45.0:
    print("STATUS: DANGER! Relay Terputus, Tegangan Terlalu Tinggi.")
else:
    print("STATUS: SAFE! Aliran Arus Menuju Speaker Stabil.")

# 2. Implementasi Perulangan (for)
print("\nMemulai pemindaian 5 titik frekuensi audio dasar:")
for f in range(5):
    print("Pemindaian Frekuensi Titik ke-", f + 1, "Aktif.")

```

#### 3. Jurusan Tata Busana (TB): Program Klasifikasi Kelayakan Kain dan Bordir

Program ini membantu desainer mendeteksi apakah panjang kain mencukupi untuk pembuatan gaun pesta dan melakukan simulasi pembuatan motif jahitan.

```python
# Program Digital Fashion Tool - Jurusan TB
print("--- SMART TEXTILE DESIGN SYSTEM ---")

# 1. Implementasi Percabangan (if-else)
panjang_kain = float(input("Masukkan panjang bahan kain yang tersedia (meter): "))
if panjang_kain >= 3.5:
    print("Rekomendasi: Bahan CUKUP untuk pembuatan Gaun Pesta.")
else:
    print("Rekomendasi: Bahan KURANG. Diperlukan tambahan kain.")

# 2. Implementasi Perulangan (for)
print("\nMesin Bordir Komputer: Membuat 4 motif bunga berulang:")
for motif in range(4):
    print("Bordir Motif Bunga Ke-", motif + 1, "telah dijahit.")

```

---

# KNOWLEDGE BASED (Bank Pengetahuan)

* **Struktur Kontrol (*Control Structure*):** Blok pernyataan dalam kode program yang menentukan arah jalannya eksekusi baris kode, apakah akan dilompati, dicabangkan, atau diulang berdasarkan parameter tertentu.
* **Percabangan (*Branching/Conditional*):** Suhu instruksi alur program yang memungkinkan komputer memilih salah satu dari beberapa jalur eksekusi berdasarkan pemenuhan kondisi logis.
* **Perulangan (*Looping*):** Instruksi algoritma yang memerintahkan komputer untuk memproses ulang suatu blok kode yang sama selama batasan pencacah belum terlampaui.
* **Indentasi (*Indentation*):** Penulisan ruang kosong (spasi/tab) di awal baris kode Python yang berfungsi mendefinisikan batas-batas kelompok blok program.
* **Boolean:** Tipe data dasar dalam logika matematika dan komputer yang hanya memiliki dua kemungkinan nilai: `True` (Benar) atau `False` (Salah).
* **Range:** Fungsi bawaan Python yang menghasilkan deret urutan angka numerik secara berurutan, sering dimanfaatkan sebagai batas perulangan pada blok `for`.

---

# TUGAS MANDIRI / ASESMEN SUMATIF (Tugas Individu)

**Spesifikasi dan Ketentuan Tugas:**
Anda diwajibkan membuat satu berkas program Python utuh menggunakan editor kode di laboratorium sekolah dengan menerapkan seluruh instruksi berikut secara berurutan:

1. **Dokumentasi Awal:** Tuliskan komentar (`#`) di baris 1 yang memuat Nama Lengkap, Kelas, Jurusan, dan Tanggal Pengerjaan.
2. **Alur Percabangan (`if-else`):**
* Buat instruksi yang meminta input nilai angka ujian produktif SMK dari pengguna (gunakan konversi `int(input(...))`).
* Gunakan struktur `if` untuk menguji: Jika nilai **lebih besar atau sama dengan 75**, program wajib menampilkan teks **"Status: Lulus"**.
* Gunakan struktur `else`: Jika nilai **di bawah 75**, program wajib menampilkan teks **"Status: Belum Lulus"**.


3. **Alur Perulangan (`for`):**
* Tepat di bawah kode percabangan, buatlah struktur perulangan `for` menggunakan bantuan `range()`.
* Program harus menampilkan kalimat **"Saya Belajar Python"** sebanyak **5 kali** secara otomatis ke layar terminal.


4. **Validitas Eksekusi:** Program harus dapat dijalankan secara bersih, runtut, tanpa ada kesalahan ketik (*typo*) ataupun kesalahan indentasi (*IndentationError*).

**Contoh Visual Terminal Hasil Uji Coba Program:**

```text
Masukkan nilai produktif SMK Anda: 80
Status: Lulus

Saya Belajar Python
Saya Belajar Python
Saya Belajar Python
Saya Belajar Python
Saya Belajar Python

```

---

# K. RUBRIK PENILAIAN

| Aspek | Skor 1 | Skor 2 | Skor 3 | Skor 4 |
| --- | --- | --- | --- | --- |
| **Pemahaman Struktur `if**` | Belum memahami penggunaan `if`, tidak ada logika percabangan di dalam kode. | Cukup memahami, namun penempatan kondisi logika atau tanda titik dua (`:`) masih keliru. | Memahami struktur `if-else` dengan baik dan dapat menentukan hasil evaluasi secara tepat. | Sangat memahami struktur `if-else`, mampu menerapkan logika percabangan bercabang secara optimal. |
| **Pemahaman Struktur `for**` | Belum memahami cara kerja perulangan, penulisan sintaks `for` salah total. | Cukup memahami, perulangan berhasil dibuat namun jumlah repetisi tidak sesuai parameter. | Memahami fungsi `for` dan `range()` secara tepat untuk mencetak perulangan data. | Sangat memahami perulangan, mampu memanfaatkan variabel iterator dengan efisiensi tinggi. |
| **Penulisan Sintaks Python** | Banyak kesalahan penulisan simbol, kurung, kutip, dan terjadi *IndentationError* massal. | Terdapat beberapa kesalahan sintaks kecil namun siswa masih kesulitan membaca pesan *error*. | Benar dalam menerapkan kaidah penulisan variabel, fungsi, tanda baca, dan indentasi Python. | Sangat baik, kode program ditulis dengan rapi, bersih, terstruktur, dan menggunakan standar industri. |
| **Program Berjalan Sesuai Tujuan** | Belum berhasil dijalankan, program langsung macet saat pertama kali di-run. | Sebagian berhasil berjalan, tetapi logika *output* masih tertukar atau tidak sesuai target soal. | Berhasil dijalankan secara penuh tanpa kendala teknik dari awal input hingga akhir *looping*. | Sangat baik, program berjalan sangat responsif, stabil, dan mampu menangani skenario input ekstrem. |
| **Presentasi Hasil** | Kurang jelas dalam memaparkan alur logika program dan cenderung pasif saat dievaluasi. | Cukup jelas dalam menerangkan program, tetapi belum mampu mendeskripsikan kaitan indentasi. | Jelas, runtun, percaya diri, dan mampu menjelaskan alur logika kontrol `if` dan `for` secara lancar. | Sangat jelas, akademis, mampu mempertahankan argumen logika koding, serta mengaitkannya dengan dunia kerja SMK. |

---

# L. PENGAYAAN DAN REMEDIAL

### 1. Pengayaan

Bagi peserta didik yang telah mencapai ketuntasan nilai dengan Skor 4 pada semua aspek, kembangkan kode program Anda menjadi sistem pakar sederhana. Integrasikan logika percabangan jamak menggunakan struktur `if`, `elif`, dan `else`. Contoh:

* Nilai $\ge 85$ $\rightarrow$ "Predikat: Sangat Baik"
* Nilai $75 - 84$ $\rightarrow$ "Predikat: Baik"
* Nilai $< 75$ $\rightarrow$ "Predikat: Kurang"
Gabungkan juga struktur perulangan di mana program dapat menanyakan kepada pengguna berapa jumlah pencetakan kalimat yang diinginkan secara dinamis melalui terminal.

### 2. Remedial

Bagi peserta didik yang belum mencapai batas kompetensi minimum, silakan pelajari, ketik ulang, dan lakukan modifikasi minor pada kerangka program acuan di bawah ini dengan bimbingan intensif dari guru pengampu:

```python
# Kerangka Remedial Bab 5
nilai_input = int(input("Masukkan angka: "))

# Evaluasi Percabangan
if nilai_input >= 75:
    print("Hasil: Lulus")
else:
    print("Hasil: Mengulang")

# Evaluasi Perulangan
print("Mulai Perulangan:")
for i in range(5):
    print("Belajar langkah demi langkah.")

```

Pastikan tombol *Tab* atau 4 spasi telah ditekan pada baris ke-5, ke-7, dan ke-12 agar program tidak mengalami kendala *IndentationError*.
