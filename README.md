# 🌆 Smart City: Data Lake & Streaming Integration (P5)
[![Spark](https://img.shields.io/badge/Engine-Spark%20Streaming-orange.svg)](https://spark.apache.org/)
[![Parquet](https://img.shields.io/badge/Storage-Apache%20Parquet-blue.svg)](https://parquet.apache.org/)
[![Python](https://img.shields.io/badge/Language-Python%203-yellow.svg)](https://www.python.org/)

Proyek Praktikum 5 ini berfokus pada pembangunan infrastruktur **Data Lake** sederhana. Kami mengintegrasikan pengiriman data *real-time* (Streaming) ke dalam format penyimpanan kolom (**Parquet**) yang efisien untuk analisis Big Data.

## 🎯 Tujuan Praktikum
- Mengimplementasikan **Data Pipeline** dari JSON Source ke Parquet Sink.
- Memahami konsep **Micro-batching** pada Apache Spark.
- Membangun **Streaming Layer** yang mampu menyimpan data secara persisten (Data Lake).
- Menampilkan metrik dasar (Total Trips, Avg Fare) melalui dashboard sederhana.

## ⚙️ Komponen Sistem
1. **Generator (`trip_generator.py`)**: Mensimulasikan aktivitas transportasi publik dalam format JSON.
2. **Spark Streamer (`streaming_trip_layer.py`)**: Mesin utama yang menangkap stream, melakukan skema validasi, dan menulisnya ke folder data.
3. **Serving Layer (`transportation_data.parquet`)**: Folder penyimpanan yang berisi file-file Parquet hasil proses Spark.
4. **Basic Dashboard**: Visualisasi awal untuk memastikan data masuk ke sistem.

## 🚀 Cara Menjalankan

### 1. Jalankan Trip Generator
Memulai simulasi pengiriman data:
```bash
python3 scripts/transportation/trip_generator.py

jalan kan 3 terminal secaraa bersamaan seperti pratiku sebelumnya
dan jangan lupa jalankan secara berurutan

📊 Hasil yang Diharapkan
Spark akan menampilkan log Batch Processing (Batch 0, 1, 2, dst).
Data yang tersimpan di Parquet memiliki skema: vendor_id, timestamp, location, fare, distance, dan vehicle_type.
Dashboard mampu membaca file Parquet dan menampilkan total akumulasi data.
