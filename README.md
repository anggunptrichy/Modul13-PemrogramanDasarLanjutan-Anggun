# Modul 13 — Variabel Class dan Variabel Instance

Repositori ini berisi contoh program praktikum Python tentang **variabel class (statis)**, **variabel instance**, serta penggunaannya dalam program sederhana. Materi ditujukan untuk pemula yang sedang mempelajari pemrograman berorientasi objek (OOP).

## Tujuan pembelajaran

Setelah mencoba program-program di folder ini, diharapkan Anda dapat:

- membedakan class sebagai cetakan dengan object sebagai hasil cetakannya;
- membuat object dengan `__init__()` dan memahami peran `self`;
- membedakan data bersama milik class dengan data milik masing-masing object;
- menggunakan method biasa, `@staticmethod`, dan `@classmethod`;
- menerapkan konsep tersebut pada contoh mahasiswa, pegawai, buku, dan karyawan.

## Isi folder

| Berkas | Materi |
| --- | --- |
| `VariabelStatis.py` | Contoh variabel class `jumlah_roda` yang dapat dibaca oleh beberapa object mobil. |
| `VariabelInstance.py` | Contoh atribut object, termasuk `warna` yang berbeda pada setiap mobil. |
| `AksesStaticVariable_InstanceVariable.py` | Menghitung jumlah mahasiswa dengan variabel class dan menyimpan nama tiap mahasiswa sebagai variabel instance. |
| `StudiKasus.py` | Melihat perbedaan perubahan atribut class `perusahaan` dengan atribut `perusahaan` khusus sebuah object pegawai. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Variabel class `pi` dan static method untuk menghitung luas serta keliling lingkaran. |
| `Latihan.py` | Menu interaktif untuk menambahkan buku dan melihat jumlah serta rata-rata harga buku. |
| `Tugas.py` | Program sederhana pengelolaan karyawan, statistik perusahaan, pencarian berdasarkan ID, dan kenaikan gaji. |

## Konsep utama

### Class dan object

**Class** adalah rancangan yang mendefinisikan data dan perilaku. **Object** atau *instance* adalah benda konkret yang dibuat berdasarkan rancangan tersebut.

```python
class Mobil:
    jumlah_roda = 4

    def __init__(self, merek):
        self.merek = merek

mobil_toyota = Mobil("Toyota")
```

Pada contoh ini, `Mobil` adalah class dan `mobil_toyota` adalah object.

### Variabel class (statis)

Variabel class didefinisikan di dalam class, tetapi di luar method. Nilainya tersedia bersama untuk object-object class tersebut. Contohnya, `jumlah_roda` atau penghitung jumlah mahasiswa.

Gunakan nama class untuk mengakses atau memperbarui nilai yang dimaksudkan sebagai data bersama, misalnya `Mobil.jumlah_roda`.

### Variabel instance

Variabel instance dimiliki oleh object tertentu dan umumnya dibuat dengan `self.nama_atribut` di dalam `__init__()`. Contohnya, `self.merek`, `self.nama`, dan `self.gaji`. Setiap object dapat memiliki nilai yang berbeda.

Python juga mengizinkan atribut ditambahkan langsung ke object, seperti `mobil1.warna = "Merah"`. Atribut tersebut hanya dimiliki object itu, tidak otomatis muncul pada object lain.

### `self`, `__init__()`, dan method

- `self` merujuk pada object yang sedang menjalankan method.
- `__init__()` dijalankan ketika object baru dibuat dan biasanya mengisi variabel instance.
- Method adalah fungsi yang didefinisikan di dalam class.

### Static method dan class method

- `@staticmethod` tidak menerima `self` atau `cls` secara otomatis. Cocok untuk fungsi yang berkaitan dengan class tetapi tidak memerlukan data object tertentu, seperti perhitungan lingkaran.
- `@classmethod` menerima class melalui parameter konvensional `cls`. Cocok untuk mengakses atau memperbarui data bersama milik class, seperti jumlah karyawan dan total gaji perusahaan.

## Menjalankan program

Pastikan Python 3 sudah terpasang. Buka terminal pada folder ini, lalu jalankan salah satu berkas:

```powershell
python .\VariabelStatis.py
```

Ganti nama berkas untuk mencoba contoh lainnya, misalnya:

```powershell
python .\AksesStaticVariable_InstanceVariable.py
python .\ImplementasiStaticVariabledanPenggunaannya.py
python .\Latihan.py
python .\Tugas.py
```

Program `Latihan.py` dan `Tugas.py` meminta masukan melalui terminal. Masukkan angka sesuai pilihan menu; untuk input harga atau gaji, program menerima angka yang dapat dikonversi ke `float`.

## Saran belajar

1. Jalankan satu berkas pada satu waktu dan amati hasilnya.
2. Ubah nilai contoh seperti nama, merek, harga, atau gaji.
3. Buat dua object, lalu bandingkan data mana yang berbeda pada setiap object dan mana yang dibagikan oleh class.
4. Pada `StudiKasus.py`, perhatikan dampak mengubah `Pegawai.perusahaan` dibandingkan `pegawai1.perusahaan`.
5. Pada program menu, coba alur tambah data, tampilkan statistik, lalu keluar.

## Catatan

- Setiap berkas adalah contoh mandiri dan dijalankan secara terpisah.
- Data yang dimasukkan ke program interaktif hanya tersimpan selama program berjalan; belum ada penyimpanan ke file atau database.
- `Latihan.py` menghitung statistik buku, tetapi belum menyimpan daftar buku untuk ditampilkan kembali.
- Program latihan mengharapkan input sesuai tipe yang diminta. Input non-angka pada menu atau kolom angka dapat menyebabkan error karena validasi input belum diterapkan.
