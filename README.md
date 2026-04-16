# Workout Tracker PWA

Simple monochrome workout tracker. Works offline, installable as desktop/mobile app via PWA.

## Deploy ke GitHub Pages (5 menit)

### 1. Buat repo baru di GitHub
- Buka [github.com/new](https://github.com/new)
- Nama repo: `workout-tracker` (atau bebas)
- Pilih **Public**
- Klik **Create repository**

### 2. Upload file
Di halaman repo yang baru dibuat, klik **uploading an existing file**, lalu drag & drop semua file ini:
```
index.html
manifest.json
sw.js
icons/
  icon-192.png
  icon-512.png
```
Klik **Commit changes**.

### 3. Aktifkan GitHub Pages
- Pergi ke **Settings** → **Pages**
- Source: **Deploy from a branch**
- Branch: **main** / **master**, folder **/ (root)**
- Klik **Save**

### 4. Buka & install
Setelah ~1-2 menit, app bisa diakses di:
```
https://<username>.github.io/<nama-repo>/
```

Di browser desktop (Chrome/Edge), klik ikon **install** di address bar → **Install app**.
Di HP, buka browser → **Add to Home Screen**.

## Fitur
- Pilih hari dalam seminggu
- Tambah latihan dengan jumlah set & rep
- Catat tiap set (klik pill set)
- Progress bar & statistik real-time
- Data tersimpan di localStorage (per perangkat)
- Offline support via Service Worker
- Installable sebagai PWA (desktop & mobile)
