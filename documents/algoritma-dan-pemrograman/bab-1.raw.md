Selamat pagi/siang siswa-siswi Kelas X SMK yang hebat, berfikir kritis, dan siap menyongsong era digital!

Kita memasuki unit pembahasan baru dalam mata pelajaran **Koding dan Kecerdasan Artifisial**. Setelah sebelumnya kita mempelajari dasar-dasar perangkat digital dan visualisasi informasi, kini kita masuk ke inti dari dunia komputer, yaitu **Bab 1: Algoritma dan Pemrograman – Konsep Dasar Algoritma dalam Pemrograman**.

Mengapa bab ini sangat krusial? Karena semua teknologi cerdas di dunia saat ini—mulai dari sistem injeksi motor modern, alat ukur audio otomatis, hingga mesin jahit komputerisasi—berjalan menggunakan perintah yang disusun berdasarkan aturan logika. Di bab ini, kalian akan belajar cara berpikir laksana seorang pemrogram (*programmer*) profesional dengan menyusun langkah-langkah penyelesaian masalah yang sistematis sebelum diubah menjadi kode program.

Berikut adalah **Buku Bacaan Bab 1**, **Knowledge Based**, dan **Tugas Individu (Asesmen Sumatif)** yang dirancang secara formal, akademis, dan kontekstual untuk bidang keahlian kalian di jurusan **Teknik Sepeda Motor (TSM)**, **Teknik Audio Video (TAV)**, dan **Tata Busana (TB)**.

---

# **BAB 1: ALGORITMA DAN PEMROGRAMAN – KONSEP DASAR ALGORITMA DALAM PEMROGRAMAN**

### **A. Pendahuluan: Logika di Balik Otomatisasi Perangkat**

Perhatikan sebuah studi kasus sederhana di sekitar kita: *Bagaimana sebuah lampu otomatis di bengkel atau studio dapat menyala?* Lampu tersebut tidak menyala secara acak. Logikanya adalah: **Jika** sakelar ditekan atau sensor mendeteksi kegelapan, **maka** aliran listrik dialirkan ke lampu sehingga lampu menyala. **Jika tidak**, maka aliran listrik diputus.

Urutan perintah logis seperti di atas dinamakan **Algoritma**. Di dunia industri modern, seluruh mesin mekanis dan elektronik memerlukan instruksi yang runtut agar dapat bekerja tanpa kesalahan. Sebelum sebuah program komputer dibuat menggunakan bahasa pemrograman teks seperti Python, seorang teknisi wajib merancang alur berpikirnya terlebih dahulu dalam bentuk algoritma yang matang.

---

### **B. Materi Konseptual**

#### **1. Pengertian Algoritma**

Dalam ilmu komputer, **Algoritma** adalah urutan langkah-langkah yang logis, sistematis, dan terstruktur dengan tujuan untuk menyelesaikan suatu masalah atau mencapai hasil tertentu.

* **Logis:** Setiap langkah harus dapat dinalar secara akal sehat dan bernilai benar atau salah secara pasti.
* **Sistematis:** Langkah-langkah disusun secara berurutan, tidak boleh melompat-lompat atau terbalik.
* **Terstruktur:** Memiliki pembagian area yang jelas antara input (bahan/data awal), proses (pengerjaan), dan output (hasil akhir).

#### **2. Fungsi Algoritma dalam Pemrograman**

Menulis kode program (*coding*) tanpa rancangan algoritma ibarat membangun gedung tanpa cetak biru (*blueprint*). Fungsi utama algoritma meliputi:

* **Mempermudah Penyelesaian Masalah:** Memecah masalah besar yang rumit menjadi instruksi-instruksi kecil yang sederhana.
* **Menjadi Dasar Pembuatan Program:** Menjadi panduan baku sebelum diterjemahkan ke dalam bahasa pemrograman teks seperti Python.
* **Mengurangi Kesalahan (*Error*):** Melalui logika yang runtut, potensi kesalahan alur kerja komputer dapat dideteksi lebih awal.
* **Memudahkan Pengujian dan Perbaikan:** Jika program mengalami malafungsi, teknisi dapat melacak langkah spesifik mana pada algoritma yang perlu diperbaiki.

#### **3. Ciri-Ciri Algoritma yang Baik**

Menurut standar akademik komputer, sebuah algoritma yang valid harus memenuhi karakteristik berikut:

1. **Memiliki Tujuan yang Jelas:** Ada masalah spesifik yang ingin diselesaikan.
2. **Langkah-langkah Tersusun Secara Logis:** Urutannya menghasilkan solusi yang tepat.
3. **Memiliki Awal dan Akhir (*Finiteness*):** Algoritma harus berhenti setelah melakukan sejumlah langkah terbatas. Tidak boleh berjalan terus-menerus tanpa henti (*infinite loop*).
4. **Dapat Dilaksanakan (*Feasibility*):** Setiap instruksi harus mampu dikerjakan oleh komputer atau manusia yang mengekskusinya.
5. **Menghasilkan Keluaran (*Output*):** Menghasilkan solusi, data baru, atau perubahan kondisi fisik perangkat setelah langkah selesai dijalankan.

---

### **C. Perbedaan Algoritma Kehidupan Sehari-hari vs Algoritma Pemrograman**

Manusia menggunakan algoritma setiap hari tanpa disadari, namun terdapat perbedaan mendasar ketika diterapkan pada sistem komputer:

* **Algoritma Kehidupan Sehari-hari:** Menggunakan bahasa manusia (*natural language*), melibatkan tindakan fisik, dan terkadang toleran terhadap ambiguitas (pernyataan yang kurang jelas).
* *Contoh:* Algoritma membuat kopi instan, algoritma meminjam buku di perpustakaan.


* **Algoritma Pemrograman:** Sangat kaku, presisi, menangani data secara eksplisit, memiliki kondisi logika formal (seperti benar/salah), dan dipersiapkan secara spesifik agar dapat dipahami oleh prosesor komputer melalui perantara kode.
* *Contoh:* Algoritma menghitung rata-rata nilai rapor, algoritma memvalidasi kecocokan kata sandi saat *login*, algoritma konversi suhu Celcius ke Fahrenheit.



---

### **D. Studi Kasus Penerapan Berdasarkan Jurusan**

#### **1. Jurusan Teknik Sepeda Motor (TSM)**

* **Algoritma Sehari-hari (Mekanik): Prosedur Menghidupkan Sepeda Motor Matic**
1. Masukkan kunci kontak ke infografis/lubang kunci.
2. Putar kunci kontak ke posisi "ON".
3. Pastikan standar samping telah dinaikkan.
4. Tarik tuas rem kiri atau kanan.
5. Tekan tombol *starter* elektrik hingga mesin berputar dan hidup.


* **Algoritma Pemrograman: Logika Sistem ECU (*Engine Control Unit*) untuk Fitur Standar Samping Otomatis**
1. **Mulai.**
2. Baca data dari *Switch Sensor* Standar Samping.
3. **Periksa Kondisi:** Jika Sensor = "Down" (Standar Turun), maka putus arus listrik ke koil pengapian (*Output*: Mesin Mati).
4. Jika Sensor = "Up" (Standar Naik), maka izinkan arus listrik mengalir ke koil (*Output*: Mesin Siap Hidup).
5. **Selesai.**



#### **2. Jurusan Teknik Audio Video (TAV)**

* **Algoritma Sehari-hari (Teknisi): Langkah Menggunakan Multitester Digital untuk Mengukur Tegangan Baterai**
1. Siapkan multitester digital dan baterai yang akan diuji.
2. Putar sakelar pemilih (*selector switch*) ke posisi DCV skala 20V.
3. Hubungkan colokan (*probe*) merah ke kutub positif (+) baterai.
4. Hubungkan colokan (*probe*) hitam ke kutub negatif (-) baterai.
5. Baca angka tegangan yang muncul pada layar LCD display.


* **Algoritma Pemrograman: Logika Mikrokontroler Voltmeter Digital**
1. **Mulai.**
2. Baca nilai tegangan analog dari pin input (*Input Data*).
3. Konversikan sinyal analog menjadi nilai digital melalui ADC (*Analog to Digital Converter*).
4. **Periksa Kondisi:** Jika Nilai Digital > 0, tampilkan angka voltase pada layar LCD (*Output*).
5. Tunggu selama 500 milidetik, lalu kembali ke langkah 2.
6. **Selesai.**



#### **3. Jurusan Tata Busana (TB)**

* **Algoritma Sehari-hari (Desainer/Penjahit): Alur Pembuatan Pola Rok Lingkaran**
1. Ukur lingkar pinggang model menggunakan pita ukur.
2. Hitung radius lingkaran pinggang dengan rumus matematika standar.
3. Bentangkan kertas pola di atas meja datar.
4. Gambar garis lingkar pinggang dan panjang rok menggunakan kapur jahit berdasarkan hitungan radius.
5. Gunting kertas pola mengikuti garis eksekusi yang telah dibuat.


* **Algoritma Pemrograman: Logika Perangkat Lunak Mesin Bordir Komputerisasi Otomatis**
1. **Mulai.**
2. Membaca berkas desain bordir berupa koordinat titik gambar grafis (Input File).
3. Gerakkan motor penggerak pemidangan (*hoop*) ke titik koordinat awal (X0, Y0).
4. Turunkan jarum jahit dan jalankan motor utama mesin untuk membuat tusukan benang.
5. **Periksa Kondisi:** Apakah semua koordinat warna benang saat ini sudah selesai dibordir? Jika "Belum", lanjutkan ke koordinat berikutnya. Jika "Ya", hentikan mesin dan bunyikan alarm (*Output*).
6. **Selesai.**



---

### **E. Rangkuman**

Algoritma adalah fondasi utama dari ilmu komputer, koding, dan kecerdasan artifisial. Kemampuan menyusun algoritma melatih kita untuk bernalar kritis dalam mengidentifikasi masalah, menentukan tujuan, merancang aksi pemecahan yang logis, dan memastikan hasil akhir yang akurat. Dengan memahami konsep algoritma, kalian telah menguasai langkah pertama yang paling krusial untuk menjadi seorang pembuat program (*programmer*) di bidang keahlian kejuruan kalian masing-masing.

---

# **KNOWLEDGE BASED (Bank Pengetahuan)**

* **Algoritma:** Rangkaian langkah instruksi logis dan terstruktur yang dibuat untuk menyelesaikan suatu problem/masalah.
* **Input:** Data, bahan baku, atau sinyal awal yang dimasukkan ke dalam sistem untuk diproses.
* **Proses:** Serangkaian tindakan matematis atau logis yang dilakukan komputer terhadap input berdasarkan instruksi algoritma.
* **Output:** Hasil akhir yang dikeluarkan oleh sistem setelah proses selesai dieksekusi (bisa berupa teks, angka, gambar, suara, atau gerakan mekanis).
* **Sistematis:** Susunan elemen atau urutan tindakan yang teratur dan saling berkaitan secara konsisten dari awal hingga akhir.
* **Infinite Loop:** Kondisi kesalahan dalam pemrograman di mana algoritma berjalan terus-menerus tanpa pernah berhenti karena tidak memiliki batasan akhir yang valid.

---

# **TUGAS INDIVIDU / ASESMEN SUMATIF**

**Petunjuk Pelaksanaan Tugas:**

1. Tugas ini bersifat mandiri (individu) untuk menguji tingkat pemahaman konseptual dan prosedural kalian mengenai rancangan algoritma.
2. Tuliskan jawaban kalian pada Lembar Kerja Peserta Didik (LKPD) atau buku tulis latihan secara rapi menggunakan bahasa Indonesia yang baik, runtut, dan logis.

**Instruksi Soal:**
Pilihlah **satu (1)** dari empat aktivitas di bawah ini yang paling kalian kuasai:

* **Pilihan A:** Menghidupkan perangkat komputer laboratorium sekolah secara aman.
* **Pilihan B:** Menghitung jumlah matematika dari penjumlahan dua buah bilangan acak.
* **Pilihan C:** Melakukan proses masuk (*Login*) ke dalam akun pembelajaran digital (*Akun Belajar.id*).
* **Pilihan D:** Membuat dan mengirimkan surat elektronik (*Email*) melalui platform Gmail.

**Ketentuan Penulisan Algoritma:**

1. Tuliskan **Judul Algoritma** dan **Tujuan Utama** dari aktivitas yang kalian pilih.
2. Gunakan susunan teks dengan bahasa sehari-hari yang mudah dipahami namun tetap formal dan baku.
3. Wajib diawali dengan kata **"Mulai"** pada langkah pertama, dan diakhiri dengan kata **"Selesai"** pada langkah terakhir.
4. Pastikan langkah-langkah penulisan disusun secara **runtut (sistematis)** dan tidak ada proses krusial yang terlewat.

*Kerjakan dengan jujur, mandiri, dan kerahkan kemampuan bernalar kritis terbaik kalian. Selamat belajar koding!*
