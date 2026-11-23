# MY PROGRESS 40 DAY

> Progress, Not Perfection. Satu Langkah Kecil Setiap Hari.

Website rutinitas pribadi 40 hari aktif. Web statis biasa: tanpa login, tanpa database, tanpa proses build.
Data setiap pengguna tersimpan di browser masing-masing (localStorage).

## Isi folder

```
index.html              Seluruh aplikasi (tampilan + kode) dalam satu file
favicon.svg             Ikon tab browser
manifest.webmanifest    Agar bisa "Tambahkan ke layar utama" di HP
README.md               Panduan ini
```

Yang wajib ada di GitHub hanya `index.html`. Dua file lainnya pelengkap.

## 1. Upload ke GitHub (lewat browser, tanpa aplikasi tambahan)

1. Buka https://github.com/new, isi nama repo (misalnya `my-progress-40-day`), pilih **Public** atau **Private**, lalu klik **Create repository**.
2. Di halaman repo yang baru, klik tautan **uploading an existing file**.
3. Ekstrak zip ini dulu di komputer. Buka folder `my-progress-40-day-web`, pilih **semua isinya** (index.html, favicon.svg, manifest.webmanifest, README.md), lalu seret ke halaman GitHub.
   - Yang diunggah adalah isi folder, bukan file zip-nya.
   - Pastikan `index.html` berada di tingkat paling atas repo, bukan di dalam subfolder.
4. Klik **Commit changes**.

## 2. Deploy ke Vercel

1. Buka https://vercel.com/new dan masuk dengan akun GitHub.
2. Pilih repo `my-progress-40-day`, klik **Import**.
3. Pengaturan:
   - **Framework Preset**: `Other`
   - **Build Command**: kosongkan
   - **Output Directory**: kosongkan (atau `.`)
4. Klik **Deploy**. Setelah selesai, Vercel memberi alamat seperti `https://my-progress-40-day.vercel.app`.

Setiap kali file di GitHub diperbarui, Vercel otomatis memperbarui website.

## Mencoba di komputer sendiri

Klik dua kali `index.html` untuk membukanya di browser. Bila ada browser yang membatasi file lokal, jalankan server kecil di folder ini, misalnya `npx serve .`, lalu buka alamat yang muncul.

## Bila halaman kosong atau tidak tampil

1. Tekan **Ctrl+Shift+R** untuk memuat ulang tanpa cache.
2. Di GitHub, pastikan `index.html` yang ada adalah versi terbaru (ukurannya sekitar 400 KB).
3. Di Vercel, buka tab **Deployments** dan pastikan deploy terakhir berstatus **Ready**.
4. Bila masih bermasalah, tekan **F12 → Console** dan kirim tangkapan layar pesan merahnya.

## Catatan penting

- **Data tersimpan di browser.** Membuka di HP dan laptop berarti datanya terpisah. Data bisa hilang bila riwayat atau data situs di browser dibersihkan. Simpan cadangan secara berkala di **Pengaturan → Data → Unduh cadangan**, dan pulihkan lewat **Pilih file cadangan**.
- **Jadwal shalat** diambil dari data Kemenag RI (lewat API MyQuran dan Aladhan metode Kemenag) sesuai tanggal dan kota. Bila tidak ada internet, jadwal dihitung sendiri dengan metode Kemenag.
- **Pengingat** muncul selama website sedang terbuka. Notifikasi saat website tertutup belum tersedia.
- **Kumpulan Doa** dimulai kosong. Teks doa diisi sendiri oleh pemilik beserta sumbernya.
- Font memakai Google Fonts (DM Serif Display, Plus Jakarta Sans, Amiri).
