# NUBRISTA FIRMWARE

Target board: ESP32 DevKit (`platformio.ini` → `[env:esp32dev]`, framework Arduino).

> Status: **struktur folder saja** — belum ada kode implementasi.

## Struktur folder

```
nubrista-firmware/
├── platformio.ini
├── README.md
├── include/
│   ├── config/                 # pin map, konstanta device, template secrets
│   ├── app/                    # tipe data global: struct telemetry, enum state/mode/fault
│   └── protocol/               # topik MQTT & skema pesan (JSON)
├── src/
│   ├── app/                    # orkestrasi alat & state machine
│   ├── drivers/
│   │   ├── moisture/           # sensor kadar air
│   │   ├── load_cell/          # timbangan (HX711) untuk susut massa
│   │   ├── climate/            # suhu & kelembapan dome (BME280/DHT22)
│   │   ├── rain/               # sensor hujan (auto-retract)
│   │   ├── motor/              # driver conveyor, limit switch, e-stop
│   │   └── storage/            # RTC + microSD untuk buffer log offline
│   └── services/
│       ├── drying_controller/  # logika auto-stop, histeresis, fail-safe
│       ├── calibration/        # koefisien & prosedur kalibrasi sensor
│       ├── telemetry/          # menyusun & mengirim data sensor
│       ├── connectivity/       # wifi manager + MQTT client (TLS)
│       ├── command_handler/    # menerima & memvalidasi perintah dari app
│       └── data_logger/        # pencatatan lokal + sinkronisasi buffer
├── lib/                        # library privat reusable (filter, util)
├── test/
│   ├── test_drying_controller/
│   ├── test_calibration/
│   └── test_protocol/
├── data/                       # file LittleFS (config default)
├── docs/                       # pin map, wiring, topik MQTT, prosedur kalibrasi
└── tools/                      # script bantu (simulator telemetri, ekspor CSV)
```

`src/main.cpp` akan dibuat saat mulai implementasi: hanya `setup()` + `loop()` yang memanggil `src/app/`.

## Aturan penempatan

- **Driver** (`src/drivers/`) hanya berisi akses hardware: inisialisasi, baca sensor, gerakkan motor. Tanpa logika keputusan.
- **Service** (`src/services/`) berisi logika & orkestrasi: kapan motor berhenti, bagaimana data dikirim/disimpan, bagaimana perintah divalidasi.
- **Header global** yang dipakai lintas modul masuk `include/`; header khusus satu modul boleh diletakkan di folder modulnya.
- **Konfigurasi** (pin, interval sampling, default target) di `include/config/`; kredensial asli di `include/config/secrets.h` dan **tidak di-commit** (lihat `.gitignore`), contohnya di `secrets.example.h`.
- **Data riset** (log CSV hasil uji) tidak disimpan di repo; taruh di luar folder ini atau di `tools/` hanya sebagai script pengolah.

## Prinsip yang memengaruhi struktur

- Alat harus tetap jalan otonom saat Wi-Fi/MQTT putus: `drying_controller` dan `data_logger` tidak boleh bergantung pada `connectivity`.
- `e_stop` dan batas aman divalidasi di firmware (`command_handler` + `motor`), bukan hanya di aplikasi.
- Logika decision (auto-stop, histeresis, fail-safe, kalibrasi) dibuat terpisah dari hardware agar bisa diuji di `test/` dengan PlatformIO native test.
