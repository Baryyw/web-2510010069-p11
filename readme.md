# Pertemuan 11–12: Card, Modal & Layout Dashboard

## Jawaban Konsep

**1. Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto`?**

`h-100` membuat semua card dalam satu baris setinggi card yang paling tinggi, sehingga rapi. `mt-auto` (di dalam `d-flex flex-column`) mendorong tombol ke dasar card, sehingga tombol tetap sejajar walaupun panjang teksnya berbeda.

**2. Empat cara menutup modal dan opsi pencegahnya.**

Tombol ×, tombol dengan `data-bs-dismiss="modal"`, klik backdrop, dan tombol Esc. Klik backdrop dicegah dengan `data-bs-backdrop="static"`, sedangkan Esc dicegah dengan `data-bs-keyboard="false"`.

**3. Manfaat `event.relatedTarget` pada `show.bs.modal`.**

Berisi tombol yang memicu modal, sehingga data `data-*` tombol tersebut bisa dibaca. Dengan begitu satu modal dapat dipakai untuk banyak baris data.

**4. Beda `offcanvas` dan `offcanvas-lg` di 375 px dan 1280 px.**

Di 375 px keduanya tersembunyi dan muncul sebagai panel geser saat dibuka. Di 1280 px `offcanvas` tetap tersembunyi sebagai panel, sedangkan `offcanvas-lg` tampil statis sebagai sidebar biasa.

**5. Mengapa sidebar sebaiknya hanya berisi navigasi?**

Agar navigasi antar-halaman terpisah jelas dari isi halaman. Filter, statistik, dan tombol aksi milik halaman diletakkan di content area, yang mendapat ruang paling besar.

**6. Beda event `input` dan `change` pada kotak pencarian.**

`input` terjadi pada setiap ketikan, hapusan, atau tempelan. `change` pada kotak teks umumnya baru terjadi setelah nilainya diubah lalu kotak kehilangan fokus (atau Enter ditekan).

**7. Kapan memakai toast, alert, dan modal?**

- Toast: konfirmasi singkat yang tidak menghentikan kerja, misalnya "Data Rina Aulia tersimpan."
- Alert: informasi penting atau kesalahan yang perlu tetap terlihat, misalnya "NIM 2310010099 sudah terdaftar."
- Modal: keputusan yang harus diambil saat itu juga, misalnya "Hapus data Rina Aulia?"

## Praktik

- Card "Mahasiswa Terbaru" (list group flush dan badge angkatan)
- Tombol Detail yang membuka modal `modal-lg`
- Pencarian hanya pada NIM dan Nama
- Filter status yang bekerja bersama pencarian

## Hasil Praktik

![Tampilan desktop](screenshot-desktop.png)

![Tampilan ponsel](screenshot-ponsel.png)

![Modal Detail](screenshot-detail.png)

![Pencarian dan filter](screenshot-filter.png)

