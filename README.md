# Konversi Mata Uang 

Aplikasi desktop konverter mata uang berbasis **Java Swing** (`JDialog`) yang dibuat dengan **NetBeans GUI Builder** untuk mata kuliah Algoritma & Pemrograman Komputer 2 (`package al_pro_kom_2_2025`).

## Fitur Utama
- **10 Pilihan Mata Uang**: Mendukung konversi silang antar 10 mata uang (AUD, EUR, HKD, IDR, JPY, KRW, MYR, SAR, SGD, dan USD).
- **Perhitungan Berbasis IDR**: Nilai uang asal dikonversi terlebih dahulu ke Rupiah (`IDR`), lalu dibagi dengan nilai tukar mata uang tujuan.
- **Format Hasil Rapi**: Hasil konversi ditampilkan dengan pembulatan 2 angka di belakang koma (`%.2f`).
- **Validasi Input**: Menampilkan pesan error melalui `JOptionPane` jika nominal yang dimasukkan bukan angka yang valid.
- **Kontrol Praktis**: Dilengkapi tombol **Konversi**, **Bersihkan** (mengosongkan input dan hasil), serta **Tutup**.

## Daftar Kurs Acuan (Statis di Kode)
| Mata Uang | Nilai Tukar ke IDR |
| --- | --- |
| AUD (Australian Dollar) | Rp10.775 |
| EUR (Euro) | Rp18.880 |
| HKD (Hongkong Dollar) | Rp2.141 |
| IDR (Indonesian Rupiah) | Rp1 |
| JPY (Japanese Yen) | Rp11.605 |
| KRW (Korean Won) | Rp12 |
| MYR (Malaysian Ringgit) | Rp3.919 |
| SAR (Saudi Arabian Riyal) | Rp4.429 |
| SGD (Singapore Dollar) | Rp12.879 |
| USD (Dolar Amerika Serikat) | Rp16.615 |

*(Catatan: Kurs bersifat statis di dalam method `getNilaiTukar()` dan tidak terhubung ke API kurs real-time.)*

## Struktur File
```text
src/al_pro_kom_2_2025/
└── KonversiMataUang.java    # Antarmuka Swing, logika konversi & daftar kurs acuan
