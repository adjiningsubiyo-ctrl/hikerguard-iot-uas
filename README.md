# HikerGuard IoT — Simulasi & Analisis Sinyal (UAS TIF-2022)

Repositori ini berisi simulasi node **HikerGuard (`HG-01`)** berbasis **ESP32** menggunakan **Wokwi** dan **ThingSpeak**, beserta bahan analisis data sinyal untuk tugas Ujian Akhir Semester (UAS) mata kuliah **TIF-2022**.

## Struktur Repositori
- `wokwi/diagram.json`: Rangkaian simulasi ESP32, sensor gerak MPU6050, tombol darurat (`ALERT`), dan indikator LED (`TX`).
- `wokwi/sketch.ino`: Firmware simulasi pengiriman data telemetri (`seq`, `rssi`, `snr`, `hdop`, `batt`, `motion`, `alert`, `scenario`) pada skenario `S1`–`S4`.
- `data/thingspeak_feed.csv`: Data hasil ekspor channel ThingSpeak.
- `analysis/analisis_sinyal_uas.md`: Analisis data sinyal dan rekomendasi teknis.

## Pemetaan Field ThingSpeak
| Field | Parameter | Keterangan |
| :--- | :--- | :--- |
| `field1` | `seq` | Nomor urut paket |
| `field2` | `rssi` | Kekuatan sinyal (dBm) |
| `field3` | `snr` | Rasio sinyal terhadap derau (dB) |
| `field4` | `hdop` | Kualitas presisi posisi GPS |
| `field5` | `batt` | Sisa daya baterai (%) |
| `field6` | `motion` | Status gerak (0 = diam, 1 = bergerak) |
| `field7` | `alert` | Status tombol darurat (0 = normal, 1 = darurat) |
| `field8` | `scenario` | Skenario uji (`1` = S1, `2` = S2, `3` = S3, `4` = S4) |

## Cara Menjalankan
1. Buat channel di ThingSpeak dengan **Field 1–8** sesuai tabel di atas, lalu salin **Write API Key**.
2. Buka proyek di Wokwi, masukkan `wokwi/diagram.json` dan `wokwi/sketch.ino`, lalu isi `WRITE_API_KEY`.
3. Jalankan simulasi dan ganti skenario (`1`–`4`) melalui Serial Monitor serta uji tombol `ALERT`.
4. Ekspor data dari ThingSpeak ke `data/thingspeak_feed.csv` dan lengkapi analisis di `analysis/analisis_sinyal_uas.md`.
