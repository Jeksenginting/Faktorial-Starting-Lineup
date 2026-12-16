# Analisis Kompleksitas Algoritma: Faktorial Iteratif vs Rekursif untuk Susunan Starting Lineup (`n!`)

Aplikasi web sederhana untuk membandingkan *running time* algoritma faktorial **iteratif** dan **rekursif** pada studi kasus menghitung banyaknya susunan *starting lineup* sepak bola. Dibuat untuk Tugas Besar Analisis Kompleksitas Algoritma (Semester Ganjil 2026/2027).

## Studi Kasus

Jika `n` pemain ditempatkan pada `n` posisi berbeda, banyaknya susunan adalah `n!`. Contoh: 11 pemain menghasilkan `11! = 39.916.800` susunan, sedangkan 20 pemain menghasilkan `20! = 2.432.902.008.176.640.000`, yang sudah melampaui batas bilangan bulat 64-bit sehingga dihitung dengan `BigInt`.

Skala `n` mengacu pada dataset FIFA 17 (`FIFA17_official_data.csv`, Kaggle oleh bryanb): skuad klub (`n` = 18 sampai 33), satu negara (`n` = 1.628), dan seluruh dataset (`n` = 17.560).

## Fitur

- **Antarmuka utama**: panel kiri untuk pengaturan, panel kanan untuk grafik dan tabel hasil.
- **Pilihan algoritma**: `Iteratif`, `Rekursif`, atau `Bandingkan keduanya`.
- **Input ukuran `n`**: satu nilai atau beberapa ukuran sekaligus (`1` sampai `10.000`, hingga `20.000` pada beban terbesar).
- **Skenario siap pakai**: Uji lengkap, skuad klub FIFA 17 (`n` = 18-33), dan skala dataset (`n` = 1.628-17.560).
- **Jenis perhitungan**: nilai eksak (`BigInt`) dan varian modulo `1.000.000.007`.
- **Tabel perbandingan**: running time iteratif dan rekursif beserta rasio rekursif/iteratif.
- **Grafik running time**, serta penanda `stack overflow` pada rekursi yang terlalu dalam.

## Metode Pengukuran

- **Pemanasan**: kedua fungsi dijalankan 2.000 kali sebelum pengukuran.
- **Pengulangan**: satu sampel adalah rata-rata dari eksekusi berturut-turut dengan total minimal 20 ms (`performance.now()`).
- **Sampel**: 11 sampel dengan urutan algoritma diselang-seling, nilai yang dilaporkan adalah median.

## Ringkasan Hasil

| Algoritma | Waktu | Memori tambahan |
|-----------|-------|-----------------|
| Faktorial iteratif | O(n) | O(1) |
| Faktorial rekursif | O(n) | O(n) |

- Iteratif sama cepat atau lebih cepat pada semua ukuran uji: selisih hingga 1,12x (nilai eksak) dan sekitar 1,36-1,39x (modulo, `n` >= 100).
- Eksponen pertumbuhan modulo mendekati 1 (iteratif 1,01 dan rekursif 1,00), sesuai teori O(n).
- Pada nilai eksak eksponen 1,82 karena biaya tiap perkalian `BigInt` membesar seiring panjang `n!`.
- Rekursif mulai *stack overflow* pada `n` sekitar 12.400 (nilai eksak, Chromium); iteratif tidak dibatasi stack.
- Untuk ukuran skuad nyata (`n` = 20-33), keduanya selesai di bawah 1 mikrodetik.

## Struktur File

- `index.html` — kode utama aplikasi (HTML dan JavaScript dalam satu berkas).
- `FIFA17_official_data.csv` — dataset pemain dan klub FIFA 17 sebagai acuan ukuran masukan.
- `Laporan-Tugas-Besar-AKA-Faktorial.docx` — laporan lengkap analisis teoretis dan hasil pengujian.

## Cara Menjalankan Secara Lokal

1. Unduh atau *clone* repositori:
   ```bash
   git clone https://github.com/<username>/<nama-repositori>.git
   cd <nama-repositori>
   ```
2. Jalankan aplikasi, cukup buka `index.html` di peramban, atau gunakan server lokal:
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000` di peramban.

> Angka waktu mutlak bergantung pada komputer dan peramban; pola pertumbuhan dan perbandingan relatifnya diharapkan serupa.

## Anggota Kelompok

| NIM | Nama |
|-----|------|
| 108072500096 | Ari Shady Kusuma |
| 108072500178 | Jeksen Nikolas Ginting |
| 108072500111 | Rhaffino Abdi Permana |

## Referensi

- Cormen, T. H., et al. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
- Levitin, A. (2012). *Introduction to the Design and Analysis of Algorithms* (3rd ed.). Pearson.
- bryanb. [FIFA/Football Players Stats Dataset (FIFA 17)](https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database). Kaggle.
- MDN Web Docs. [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) dan [Performance.now()](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now).
- 
