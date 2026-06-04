# 📦 Gas Sensor Modbus Monitoring Platform

Repository ini berisi project **Gas Sensor Modbus Monitoring Platform** yang dikembangkan menggunakan **Python 3.10**, **PyModbus**, **SQLite**, **MQTT**, dan **Node-RED Dashboard**.

Project ini berfungsi sebagai platform monitoring terpusat untuk perangkat **Modbus RTU yang terhubung melalui Modbus TCP Gateway**, dengan kemampuan melakukan polling data secara otomatis berdasarkan interval yang dapat dikonfigurasi, menyimpan data historis, mengirim data melalui MQTT, serta menampilkan data secara real-time pada dashboard Node-RED.

---

## 🎯 Tujuan Project

Platform ini dirancang untuk kebutuhan monitoring industri dan IoT yang memerlukan:

* Monitoring multi-gateway Modbus TCP
* Monitoring multi-slave dalam satu gateway
* Konfigurasi register secara dinamis
* Polling interval yang berbeda untuk setiap jenis sensor
* Penyimpanan data historis
* Integrasi MQTT
* Dashboard monitoring real-time menggunakan Node-RED
* Pengelolaan alarm dan notifikasi (future development)

---

## ⚙️ Teknologi yang Digunakan

### Backend

* Python 3.10.11
* AsyncIO
* PyModbus
* SQLite3
* Paho MQTT
* Logging (TimedRotatingFileHandler)

### Dashboard

* Node-RED
* FlowFuse Dashboard

### Communication Protocol

* Modbus TCP
* MQTT

---

## 🏗️ Arsitektur Sistem

Sistem menggunakan pendekatan **Backend Service + Dashboard Visualization**.

```text
Modbus RTU Devices
        │
        ▼
Modbus TCP Gateway
        │
        ▼
Python Monitoring Service
        │
        ├── Modbus Polling Engine
        ├── Data Processing
        ├── Alarm Engine
        ├── SQLite Storage
        └── MQTT Publisher
        │
        ▼
MQTT Broker
        │
        ▼
Node-RED Dashboard
```

---

## 🔄 Alur Kerja Sistem

### 1. Konfigurasi Perangkat

User mendaftarkan:

* Gateway
* Slave Device
* Register Modbus
* Polling Profile

ke dalam database SQLite.

---

### 2. Polling Data

Backend akan membaca konfigurasi dari database kemudian membuat polling scheduler secara otomatis.

Contoh:

```text
Gateway A
├── Gas Sensor       → 1 detik
├── Power Meter      → 5 detik
└── Temp/Humidity    → 30 detik

Gateway B
├── Gas Sensor       → 1 detik
└── Temperature      → 30 detik
```

Setiap polling group akan dieksekusi sesuai interval yang telah ditentukan.

---

### 3. Pemrosesan Data

Data Modbus yang diterima akan:

* Decode berdasarkan datatype
* Dikonversi menggunakan scaling factor
* Dicek terhadap alarm rule
* Disimpan sebagai live value
* Disimpan sebagai historical value

---

### 4. Penyimpanan Data

Sistem menyimpan dua jenis data:

#### Live Data

Menyimpan nilai terakhir dari setiap register.

Contoh:

```text
CO          = 120 ppm
CH4         = 450 ppm
Temperature = 32 °C
```

#### Historical Data

Menyimpan seluruh histori pembacaan sensor untuk kebutuhan:

* Trending
* Analytics
* Reporting
* Alarm Investigation

---

### 5. MQTT Publishing

Setelah data berhasil diproses, backend akan mempublikasikan data ke MQTT.

Contoh topic:

```text
modbus/GW001/slave1
```

Payload:

```json
{
  "co": 120,
  "ch4": 450,
  "temperature": 32.5
}
```

---

### 6. Dashboard Monitoring

Node-RED akan menerima data MQTT dan menampilkan:

* Status Gateway
* Status Slave
* Live Sensor Value
* Historical Trend
* Alarm Status
* Device Health Monitoring

---

## 📊 Fitur Utama

### Gateway Management

* Multi Gateway Support
* Online / Offline Detection
* Connection Pooling

### Modbus Management

* Multi Slave Support
* Register Mapping
* Multiple Function Code
* Datatype Conversion

### Polling Engine

* Configurable Polling Interval
* Async Processing
* Worker Queue
* Gateway-Based Scheduling

### Data Storage

* SQLite Database
* Live Data Storage
* Historical Data Storage

### MQTT Integration

* Real-Time Publishing
* Topic-Based Architecture

### Logging

* Application Log
* Modbus Communication Log
* Error Log
* Automatic Log Rotation (7 Days)

---

## 🚀 Future Development

Beberapa fitur yang direncanakan untuk pengembangan selanjutnya:

* Web Configuration Interface
* Alarm Notification via Telegram
* Email Notification
* REST API
* Multi User Management
* PostgreSQL Support
* Timeseries Database Support (InfluxDB / TimescaleDB)
* Docker Deployment
* OTA Configuration Update

---

## 📌 Use Cases

Platform ini cocok digunakan untuk:

* Gas Monitoring System
* Environmental Monitoring
* Machine Monitoring
* Utility Monitoring
* Energy Monitoring
* Industrial IoT Gateway
* SCADA Data Collection
* Data Logger System