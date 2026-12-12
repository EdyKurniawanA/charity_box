# Smart IoT Security Charity Box — Arduino Mega, ESP32-CAM, Biometric & GPS

An end-to-end **Embedded IoT Security System** combining custom PCB hardware, biometric fingerprint authentication, live ESP32-CAM streaming, GPS location tracking, vibration tamper alerts, Telegram Bot control, and SIM800L SMS fallback.

> **Portfolio & Case Studies:** [edykurniawana.github.io](https://edykurniawana.github.io/)

## Custom PCB Schematic
![Smart IoT Security Box Custom PCB Schematic](skematik_pcb_page-0001.jpg)

## Executive Summary (English)
Built to secure physical donation boxes against theft and tampering using multi-layered hardware + cloud telemetry:
- **Main Controller:** Arduino Mega 2560 managing sensors, relay lock, LCD status display, buzzer, and SMS backup.
- **Hybrid Vision & Alerts:** ESP32-CAM running a local web streaming server + Telegram Bot remote photo/command control.
- **Biometric Access Control:** R307 / DY50 optical fingerprint sensor controlling the electronic relay lock with instant Telegram logs.
- **Anti-Tamper & Location Tracking:** Vibration sensor triggers local buzzer + Telegram alerts; GPS NEO-6M reports live coordinates; SIM800L provides SMS backup when Wi-Fi is unavailable.

---

## Dokumentasi Lengkap (Bahasa Indonesia)

### Gambaran Umum
Proyek sistem keamanan IoT untuk Kotak Amal Nurul Ilmi menggunakan **Arduino Mega**, **ESP32-CAM**, **Telegram Bot**, dan berbagai sensor keamanan. Sistem ini menyediakan autentikasi sidik jari, pelacakan GPS, streaming kamera langsung, peringatan getaran, dan notifikasi jarak jauh.

### Komponen Utama
- **Arduino Mega 2560** — Mikrokontroler utama
- **ESP32-CAM** — Modul kamera untuk streaming web & pengiriman foto ke Telegram
- **Sensor Sidik Jari (R307 / DY50)** — Autentikasi biometrik pembuka kunci
- **GPS NEO-6M** — Pelacakan koordinat lokasi jarak jauh
- **LCD I2C 16x2** — Tampilan status sistem
- **Sensor Getaran** — Deteksi upaya pembobolan/gerakan mencurigakan
- **Buzzer & Modul Relay** — Alarm suara dan kontrol kunci pintu elektronik
- **SIM800L** — Komunikasi SMS cadangan saat jaringan Wi-Fi terputus

### Struktur Repositori
```text
├── arduino_mega_main/          # Firmware utama Arduino Mega & konfigurasi SMS backup
├── CameraWebServer/            # Firmware hybrid ESP32-CAM (Web Server + Telegram Bot)
├── gpd_neo_8m/                 # Modul pengujian & parsing GPS
├── telegram_config/            # Konfigurasi perintah & notifikasi Telegram
├── skematik_pcb.pdf            # File skematik PCB resolusi tinggi
└── skematik_pcb_page-0001.jpg  # Preview gambar skematik PCB
```

---

### Author
**Edy Kurniawan Aksan** — Electrical Engineering | Computer Vision, Python Automation & Web Monitoring  
Portfolio: [edykurniawana.github.io](https://edykurniawana.github.io/) • LinkedIn: [edy-kurniawan-a-](https://www.linkedin.com/in/edy-kurniawan-a-/)
