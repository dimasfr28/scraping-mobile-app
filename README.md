# Android Emulator Automation - Screen Recording System

Sistem otomasi untuk menjalankan Android emulator dan merekam layar aplikasi mobile **SITS Dishub Surabaya** secara terjadwal menggunakan Appium.

## Deskripsi

Script ini melakukan:
1. Menjalankan Android Emulator secara otomatis
2. Menjalankan Appium Server
3. Membuka aplikasi SITS Dishub Surabaya
4. Mencari lokasi "PCTL TUNJUNGAN UTARA FIX"
5. Merekam layar selama **18 menit** (dibagi 6 segmen @ 3 menit)
6. Menyimpan hasil recording dan mematikan emulator

## Persyaratan Sistem

### Software yang Dibutuhkan

| Software | Versi | Keterangan |
|----------|-------|------------|
| Python | 3.10+ | Runtime utama |
| Android SDK | - | Untuk emulator |
| Appium | 1.22.0+ | Automation framework |
| Node.js | - | Untuk menjalankan Appium |
| ADB | - | Android Debug Bridge |

### Library Python

```bash
pip install appium-python-client
pip install selenium
pip install schedule
pip install pytz
pip install psutil
```

### Android Virtual Device (AVD)

- **Nama AVD**: `Pixel_2`
- **Platform Version**: Android 11.0
- **Target App Package**: `com.edishub.sitsdishubsurabaya`

## Konfigurasi

### Path Emulator

Sesuaikan path emulator di bagian awal script:

```python
emulator_path = "C:\\Users\\Dimas Firmansyah\\AppData\\Local\\Android\\Sdk\\emulator\\emulator.exe"
avd_name = "Pixel_2"
```

### Appium Server

```python
server_url = 'http://127.0.0.1:4726/wd/hub'
appium_port = 4726
```

---

## ⏰ Cara Mengatur Jadwal (JAM)

### Lokasi Pengaturan Jadwal

Jadwal diatur pada fungsi `schedule_task()` di baris:

```python
def schedule_task():
    # ...

    # UBAH BAGIAN INI UNTUK MENGATUR JAM
    schedule.every().hour.at(":55").do(start_emulator_and_automation).tag('automation')
```

### Format Pengaturan Waktu

| Contoh Code | Keterangan |
|-------------|------------|
| `schedule.every().hour.at(":55")` | Setiap jam pada menit ke-55 (08:55, 09:55, 10:55, dst) |
| `schedule.every().hour.at(":00")` | Setiap jam tepat (08:00, 09:00, 10:00, dst) |
| `schedule.every().hour.at(":30")` | Setiap jam pada menit ke-30 (08:30, 09:30, dst) |

### Contoh Pengaturan Jadwal Lainnya

```python
# Jalankan setiap 2 jam
schedule.every(2).hours.do(start_emulator_and_automation)

# Jalankan pada jam tertentu setiap hari
schedule.every().day.at("08:00").do(start_emulator_and_automation)
schedule.every().day.at("14:00").do(start_emulator_and_automation)
schedule.every().day.at("20:00").do(start_emulator_and_automation)

# Jalankan beberapa kali sehari (multiple schedule)
schedule.every().day.at("06:00").do(start_emulator_and_automation)
schedule.every().day.at("12:00").do(start_emulator_and_automation)
schedule.every().day.at("18:00").do(start_emulator_and_automation)

# Jalankan setiap 30 menit
schedule.every(30).minutes.do(start_emulator_and_automation)

# Jalankan pada hari tertentu
schedule.every().monday.at("08:00").do(start_emulator_and_automation)
schedule.every().friday.at("17:00").do(start_emulator_and_automation)
```

### Zona Waktu

Script menggunakan **zona waktu WIB (Asia/Jakarta)**:

```python
wib_timezone = pytz.timezone("Asia/Jakarta")
```

---

## Cara Menjalankan

### 1. Jalankan Notebook

Buka file `get_data.ipynb` di Jupyter Notebook dan jalankan cell.

### 2. Jalankan Manual (Testing)

Jika ingin menjalankan langsung tanpa scheduler:

```python
# Tambahkan di akhir script atau cell baru
start_emulator_and_automation()
```

### 3. Menghentikan Script

Tekan `Ctrl+C` untuk menghentikan scheduler.

---

## Alur Kerja Automasi

```
┌─────────────────────────────────────────────────────────────┐
│                    SCHEDULER DIMULAI                        │
│                  (Menunggu jadwal)                          │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [1/6] Mematikan emulator lama (jika ada)                   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [2/6] Menjalankan Appium Server (port 4726)                │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [3/6] Memulai Android Emulator (Pixel_2)                   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [4/6] Menunggu Device Siap                                 │
│        - ADB connection                                     │
│        - Boot completed                                     │
│        - Package manager ready                              │
│        - Target app check                                   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [5/6] Appium Automation                                    │
│        - Buka app SITS Dishub                               │
│        - Search "tunjungan"                                 │
│        - Klik "PCTL TUNJUNGAN UTARA FIX"                    │
│        - Screen recording 18 menit (6 segmen x 3 menit)     │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  [6/6] Cleanup                                              │
│        - Mematikan emulator                                 │
│        - Mematikan Appium server                            │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                KEMBALI KE SCHEDULER                         │
│              (Menunggu jadwal berikutnya)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Output Files

### Video Recording

File video disimpan dengan format:
```
screen_recording_YYYYMMDD_HHMMSS_segN.mp4
```

Contoh:
- `screen_recording_20260114_150633_seg1.mp4`
- `screen_recording_20260114_150933_seg2.mp4`
- ... hingga seg6

### Log Files

Log disimpan di folder `automation_logs/`:
```
automation_logs/automation_YYYYMMDD_HHMMSS.log
```

### Screenshot Error

Jika terjadi error, screenshot disimpan:
```
screenshot_error_YYYYMMDD_HHMMSS.png
```

---

## Fitur Keamanan

### Lock Mechanism

Script memiliki **lock mechanism** untuk mencegah multiple instances berjalan bersamaan:

- Jika task sebelumnya masih berjalan, task baru akan di-**skip**
- Mencegah konflik dan resource competition
- Statistik skipped runs dicatat

### Task Overlap Detection

```
⚠ TASK OVERLAP DETECTED!
⚠ Task sebelumnya masih berjalan sejak 2026-01-14 15:05:00 WIB
⚠ MELEWATI EKSEKUSI INI untuk mencegah konflik
```

### Warning Durasi

Jika durasi eksekusi > 1 jam, sistem akan memberikan warning.

---

## Statistik

Script mencatat statistik berikut:
- Total runs
- Successful runs
- Failed runs
- Skipped runs (karena overlap)
- Durasi run terakhir
- Success rate

---

## Troubleshooting

### Appium Tidak Ditemukan

```
✗ Appium tidak ditemukan!
Instalasi Appium: npm install -g appium
```

**Solusi**: Install Appium via npm:
```bash
npm install -g appium
```

### Device Tidak Terdeteksi

**Solusi**:
1. Pastikan Android SDK terinstall
2. Pastikan AVD "Pixel_2" sudah dibuat
3. Jalankan `adb devices` untuk verifikasi

### Target App Tidak Ditemukan

**Solusi**: Install aplikasi `com.edishub.sitsdishubsurabaya` di emulator terlebih dahulu.

### Port Sudah Digunakan

Script akan otomatis mematikan Appium server lama jika port 4726 sudah digunakan.

---

## Durasi Estimasi

| Tahap | Durasi |
|-------|--------|
| Start Emulator | ~10 detik |
| Boot Complete | ~30 detik |
| Device Ready | ~50 detik |
| App Launch | ~10 detik |
| Screen Recording | 18 menit |
| **Total per Siklus** | **~20 menit** |

---

## Catatan Penting

1. **Pastikan emulator path sesuai** dengan lokasi instalasi Android SDK Anda
2. **AVD harus sudah dibuat** sebelum menjalankan script
3. **Aplikasi target harus terinstall** di emulator
4. **Jangan jalankan multiple instances** - script sudah memiliki lock mechanism
5. **Perhatikan durasi recording** (18 menit) saat mengatur jadwal

---

## Author

Script ini dibuat untuk keperluan monitoring CCTV SITS Dishub Surabaya.
