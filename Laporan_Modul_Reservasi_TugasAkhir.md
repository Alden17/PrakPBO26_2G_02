# Laporan Individu Proyek Akhir PBO
## Modul Reservasi – Nina Rasa

**Program Studi:** D-IV Teknik Informatika  
**Mata Kuliah:** Pemrograman Berorientasi Objek  
**Nama:** [Alden Dzakwan S]  
**NIM:** [254107020106]  

---

## 1. Deskripsi Modul

Modul reservasi digunakan untuk mengelola pemesanan meja secara online pada aplikasi Nina Rasa. Pengguna dapat melakukan reservasi dengan mengisi data yang diperlukan, termasuk jumlah orang yang akan datang. Sistem kemudian memeriksa ketersediaan meja dan memilih meja yang kapasitasnya sesuai dengan jumlah orang tersebut. Modul ini berfokus pada proses reservasi online, bukan pencatatan reservasi secara langsung di tempat.

Refactoring pada proyek PBO bertujuan mengubah struktur kode agar menerapkan pemrograman berorientasi objek. Fitur dan database yang sudah ada pada proyek sebelumnya tetap dipertahankan; perubahan dilakukan pada struktur dan pembagian tanggung jawab kode.

## 2. Ruang Lingkup dan Alur Kerja

Alur modul reservasi dimulai ketika pengguna mengirimkan data reservasi. Layanan reservasi menerima data tersebut, memeriksa ketersediaan meja melalui denah meja, lalu menentukan meja yang dapat menampung jumlah orang. Jika meja yang sesuai tersedia, data reservasi diproses dan status reservasi dikelola oleh sistem. Jika tidak tersedia meja yang memenuhi kapasitas, sistem memberikan informasi bahwa reservasi belum dapat dipenuhi.

## 3. Class Diagram Modul

```mermaid
classDiagram
    class Reservasi {
        -dataReservasi
        -jumlahOrang
        -status
    }
    class Meja {
        -nomorMeja
        -kapasitas
        -status
    }
    class DenahMeja {
        -daftarMeja
        +cariMejaTersedia(jumlahOrang)
    }
    class LayananReservasi {
        -denahMeja
        +buatReservasi(dataReservasi)
    }
    class StatusReservasi {
        <<enumeration>>
    }
    LayananReservasi --> DenahMeja : menggunakan
    LayananReservasi --> Reservasi : mengelola
    DenahMeja o-- Meja : menyimpan
    Reservasi --> StatusReservasi : memiliki
```

Diagram di atas menunjukkan pembagian tanggung jawab berdasarkan nama class pada paket `ninarasa.reservasi` di proyek. Atribut dan operasi ditampilkan secara konseptual; sesuaikan dengan deklarasi sebenarnya pada kode sumber.

## 4. Pembagian Tanggung Jawab Class

| Class | Tanggung jawab |
|---|---|
| `Reservasi` | Menyimpan data reservasi yang dibuat oleh pengguna. |
| `Meja` | Menyimpan informasi meja, seperti nomor dan kapasitas meja. |
| `DenahMeja` | Mengelola daftar meja dan membantu pencarian meja yang sesuai dengan jumlah orang. |
| `LayananReservasi` | Menangani alur atau logika proses reservasi dengan menggunakan objek yang dibutuhkan. |
| `StatusReservasi` | Menyediakan pilihan status yang digunakan dalam proses reservasi. |

Pemisahan tersebut bertujuan agar class data tidak sekaligus menangani seluruh proses bisnis. Logika pencarian meja dan proses reservasi ditempatkan pada bagian layanan atau pengelola yang sesuai.

## 5. Penerapan Konsep Pemrograman Berorientasi Objek

### 5.1 Class dan Object

Modul menggunakan beberapa class, yaitu `Reservasi`, `Meja`, `DenahMeja`, `LayananReservasi`, dan `StatusReservasi`. Class menjadi cetakan untuk membuat objek yang mewakili data reservasi, meja, serta komponen yang menjalankan proses reservasi.

### 5.2 Enkapsulasi

Data pada objek sebaiknya disimpan menggunakan atribut `private` atau `protected`. Akses dan perubahan data dilakukan melalui constructor, getter, setter, atau method yang disediakan. Dengan demikian, data reservasi dan informasi meja tidak diubah secara langsung dari bagian program lain.

### 5.3 Single Responsibility Principle (SRP)

Setiap class memiliki tanggung jawab yang berbeda. `Reservasi` berfokus pada data reservasi, `Meja` pada informasi meja, `DenahMeja` pada pengelolaan dan pencarian meja, sedangkan `LayananReservasi` menangani alur proses reservasi. Pembagian ini membuat kode lebih mudah dipahami dan dirawat.

### 5.4 Dependency Inversion Principle (DIP)

Agar memenuhi DIP sesuai panduan proyek, layanan reservasi sebaiknya menerima dependensi melalui constructor dengan tipe interface atau abstract class, bukan membuat sendiri objek implementasinya di dalam layanan. Dengan cara ini, implementasi pencarian atau penyedia data meja dapat diganti tanpa mengubah logika utama layanan.

### 5.5 Pewarisan dan Polimorfisme

Panduan proyek mensyaratkan satu hierarki yang terdiri dari satu class induk dan dua subclass. Method pada subclass harus di-override dan dipanggil melalui referensi bertipe class induk, tanpa memeriksa jenis objek menggunakan `if` atau `switch`.

Untuk kebutuhan reservasi, hierarki yang dapat digunakan adalah `Reservasi` sebagai class induk, dengan `ReservasiReguler` dan `ReservasiRombongan` sebagai subclass. Reservasi reguler digunakan untuk 2–4 orang, sedangkan reservasi rombongan digunakan untuk 4–8 orang. Perbedaan aturan atau perilaku masing-masing jenis ditempatkan pada method yang dioverride oleh subclass.

### 5.6 Interface

Panduan proyek juga mensyaratkan satu interface yang diimplementasikan oleh dua class. Interface digunakan sebagai kontrak agar dua implementasi menyediakan method yang sama, tetapi dapat memiliki cara kerja berbeda. Layanan yang membutuhkan kemampuan tersebut sebaiknya bergantung pada tipe interface, bukan pada salah satu class implementasi.

### 5.7 Open/Closed Principle (OCP)

Modul diharapkan terbuka untuk penambahan jenis reservasi baru, tetapi tidak mengharuskan perubahan pada class layanan yang menggunakannya. Contohnya, jenis reservasi baru dapat ditambahkan sebagai subclass dari `Reservasi` dengan mengimplementasikan perilakunya sendiri. Layanan tetap menerima objek melalui tipe induk sehingga tidak perlu menambahkan percabangan berdasarkan jenis reservasi.

## 6. Alasan Pemilihan Desain

Class `Reservasi` digunakan untuk merepresentasikan data dan konsep umum reservasi, sedangkan subclass reguler dan rombongan memisahkan aturan berdasarkan jumlah orang. Pemisahan ini membuat perilaku tiap jenis reservasi dapat dikembangkan tanpa menumpuk pemeriksaan jenis pada satu class.

Interface digunakan sebagai kontrak untuk komponen yang memiliki lebih dari satu implementasi. Dependensi diberikan melalui constructor agar layanan tidak terikat pada implementasi tertentu. Class layanan, entitas, dan pengelola data juga dipisahkan agar setiap class memiliki tanggung jawab yang jelas.

## 7. Kesimpulan

Modul reservasi Nina Rasa bertujuan memproses reservasi meja secara online dengan memilih meja yang kapasitasnya sesuai dengan jumlah orang. Penerapan OOP dilakukan melalui pemisahan class berdasarkan tanggung jawab, enkapsulasi data, serta penggunaan pewarisan, polimorfisme, interface, dan prinsip SOLID. Struktur akhir perlu memastikan seluruh class benar-benar dipanggil dalam aplikasi terintegrasi dan dapat ditunjukkan saat demonstrasi.

---

**Catatan penyesuaian sebelum dikumpulkan:** Panduan proyek menetapkan minimal tiga class konkret, satu hierarki (satu induk dan dua subclass), satu interface dengan dua implementor, SRP, DIP melalui constructor, serta demonstrasi OCP. Arsip proyek yang diberikan menampilkan nama file pada paket reservasi: `Reservasi`, `Meja`, `DenahMeja`, `LayananReservasi`, dan `StatusReservasi`. Isi kode di dalam arsip RAR belum dapat diverifikasi pada sesi ini, sehingga bagian pewarisan, interface, dan DIP di atas merupakan rancangan penerapan yang perlu dicocokkan dengan implementasi aktual. Jangan menyatakan komponen tersebut sudah diterapkan apabila belum ada pada kode.
