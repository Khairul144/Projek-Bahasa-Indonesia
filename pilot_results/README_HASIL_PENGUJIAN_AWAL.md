# Berkas Ringkasan Pengujian Awal Benchmark

Isi folder ini merupakan ringkasan hasil uji awal berdasarkan log notebook pembungkus yang dieksekusi pada Google Colab tanggal 21 Desember 2026, pukul 09.41 WIB.

## File
- `benchmark_summary_pilot.csv`: ringkasan mean dan standar deviasi yang tercatat, serta ukuran serialisasi.
- `time_ratio_pilot.csv`: rasio waktu rata-rata untuk semua pasangan algoritma dan tiap operasi. Definisi rasio = mean waktu algoritma pembilang / mean waktu algoritma penyebut.
- `aggregate_throughput_pilot.csv`: throughput agregat yang dihitung dari waktu rata-rata per operasi.
- `signature_size_distribution_pilot.csv`: distribusi panjang tanda tangan dari 200 sampel per algoritma.
- `environment_info_pilot.txt`: lingkungan pengujian yang tercatat.
- `*_pilot.png`: enam grafik ringkasan untuk mean waktu dan ukuran data.

## Batasan bukti
Berkas ini **bukan pengganti `benchmark_raw.csv`** dan tidak memuat seluruh 10 nilai per-batch ataupun 30 nilai key-generation. Data mentah CSV, statistik lengkap, serta PDF laporan dibuat oleh notebook saat dijalankan. Ringkasan disusun dari hasil yang tercatat pada log notebook pembungkus; jangan menganggap data ini sebagai raw measurement.

Pengujian berasal dari satu sesi Google Colab. Hasil hanya menggambarkan sesi dan versi perangkat lunak yang disebutkan, bukan performa universal. Key generation RSA-3072 menunjukkan variasi tinggi. Lakukan pengujian ulang dalam beberapa sesi independen sebelum menarik kesimpulan final.

## Throughput
Semua angka throughput utama pada file ini menggunakan definisi agregat: jumlah seluruh operasi / total waktu seluruh batch dengan jumlah operasi per batch yang sama. Nilai ini sama dengan 1 / mean waktu per operasi (dalam detik). Rata-rata throughput per-batch bukan angka utama.

## Validasi
Log pengujian mencatat bahwa pesan asli berhasil diverifikasi dan pesan yang dimodifikasi ditolak untuk ketiga algoritma.
