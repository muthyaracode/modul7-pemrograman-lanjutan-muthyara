# Modul 7: Inheritance dan Overriding

Folder ini berisi contoh program Python untuk belajar **pewarisan (inheritance)** dan **penggantian metode (method overriding)**. Contoh-contohnya dibuat sederhana agar mudah dicoba dan dipelajari oleh pemula.

## Materi yang dipelajari

- Membuat kelas turunan (*subclass*) dari kelas induk (*superclass*).
- Menggunakan metode dan atribut yang diwarisi dari kelas induk.
- Membuat inheritance tunggal dan bertingkat.
- Mengganti metode kelas induk di kelas turunan (overriding).
- Memanggil metode kelas induk menggunakan `super()`.
- Memahami bahwa Python tidak mendukung *method overloading* berdasarkan jumlah parameter seperti beberapa bahasa lain.

## Daftar file

| File | Isi singkat |
| --- | --- |
| `KonsepInheritance.py` | Contoh dasar inheritance dengan kelas `Animal` dan `Dog`. |
| `SingleInheritance.py` | Contoh inheritance tunggal dengan kelas `Animal` dan `Bird`. |
| `SubclassdariSuperclass.py` | Contoh subclass yang menambahkan atribut dan metode sendiri. |
| `PewarisanBertingkat.py` | Contoh pewarisan bertingkat dari `Animal` ke `Bird`, lalu ke `Penguin`. |
| `LatihanInheritance.py` | Contoh kelas `Person`, `Student`, dan `Teacher` dengan `super()`. |
| `TugasInheritance.py` | Studi kasus inheritance untuk produk, buku, dan laptop. |
| `TokoOnlineInheritance.py` | Contoh inheritance untuk produk elektronik dan pakaian. |
| `KonsepOverriding.py` | Contoh dasar overriding metode `sound()`. |
| `LatihanOverriding.py` | Latihan overriding metode `greet()`. |
| `OverridingMetode.py` | Contoh overriding yang tetap memanggil metode induk dengan `super()`. |
| `MetodeSuper().py` | Contoh penggunaan `super()` pada kelas karyawan. |
| `StudiKasusOverriding.py` | Studi kasus overriding untuk jenis rekening bank. |
| `TugasBankAccountOverriding.py` | Contoh menghitung bunga dengan metode yang dioverride. |
| `OverloadingTidakDidukungPython.py` | Penjelasan lewat contoh bahwa definisi metode kedua dengan nama sama menggantikan definisi pertama. |

## Persiapan

1. Pasang Python 3 di komputer. Unduh dari [python.org](https://www.python.org/downloads/) jika belum terpasang.
2. Buka terminal atau PowerShell.
3. Pastikan Python dapat digunakan dengan menjalankan:

   ```bash
   python --version
   ```

   Pada beberapa komputer Windows, perintahnya adalah `py --version`.

## Cara menjalankan contoh

Masuk ke folder proyek melalui terminal, lalu jalankan salah satu file. Contohnya:

```bash
python KonsepInheritance.py
```

Untuk file yang namanya mengandung tanda kurung, gunakan tanda kutip:

```bash
python "MetodeSuper().py"
```

Jika perintah `python` tidak dikenali di Windows, coba gunakan `py`, misalnya `py KonsepInheritance.py`.

Setiap file dapat dijalankan secara terpisah dan akan menampilkan hasilnya di terminal. Cobalah mengubah nama kelas, nilai, atau isi metode, lalu jalankan kembali program untuk melihat perbedaannya.
