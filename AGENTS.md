---
description: Aturan workspace untuk sinkronisasi dan pemanggilan (summon) memori lintas device menggunakan GitHub dan Antigravity.
---

# Cross-Device Memory Rules

Workspace ini digunakan lintas device oleh pengguna melalui Antigravity dan GitHub (`https://github.com/nurpb/pm-intern-rich-products`).

## 1. Memanggil Memori (Summon Memory)
- Sumber memori lintas device berada di file `MEMORY.md` (dan `sync-test.md` untuk tes verifikasi).
- Jika pengguna mengirim prompt verifikasi seperti `"mengetik kata"`, meminta `"summon memory"`, `"cek memori"`, atau melanjutkan pekerjaan dari device lain:
  1. Jalankan `git pull origin main` terlebih dahulu (jika koneksi/Git tersedia) agar perubahan terbaru dari device lain ditarik.
  2. Baca ulang `MEMORY.md` setelah `git pull` untuk memastikan data terbaru.
  3. Jawab sesuai isi memori terbaru (misalnya untuk prompt `"mengetik kata"`, jawab langsung kata verifikasi yang tercatat di `MEMORY.md`).

## 2. Menyimpan Memori Lintas Device
- Jika pengguna meminta menyimpan catatan, progres, atau informasi baru agar terbawa ke device lain:
  1. Perbarui `MEMORY.md` secara ringkas dan terstruktur (sertakan tanggal pembaruan).
  2. Jalankan `git add MEMORY.md`, `git commit`, dan `git push origin main` agar langsung tersedia di GitHub.
  3. Jika pengguna juga meminta sinkronisasi ke Google Drive dan plugin `gdrive` tersedia, unggah/perbarui juga salinan `MEMORY.md` di Google Drive.

## 3. Memori Saat Ini
@[Cross-Device Memory](MEMORY.md)
