# MotionDarkness — GitHub APK builder

## Cara membuat APK dari GitHub (bisa lewat browser HP)

1. Buat repository baru di GitHub, misalnya `MotionDarkness-Android`.
2. Upload seluruh isi folder proyek ini ke root repository (jangan upload folder pembungkusnya saja).
3. Buka tab **Actions** dan izinkan Actions jika diminta.
4. Pilih workflow **Build MotionDarkness APK**, lalu tekan **Run workflow**. Workflow juga berjalan otomatis setiap ada push ke branch `main`.
5. Setelah selesai, buka hasil run workflow → bagian **Artifacts** → unduh `MotionDarkness-debug-apk`.
6. Ekstrak ZIP artifact, lalu instal `app-debug.apk` di perangkat Android. Android mungkin meminta izin instalasi dari sumber tersebut.

## Catatan

- APK yang dihasilkan adalah **debug APK** untuk uji coba pribadi, belum APK rilis bertanda tangan.
- HTML disimpan di `www/index.html`. Jika mengubah HTML, ganti file itu lalu commit/push; workflow akan membangun APK baru.
- Aplikasi ini memuat beberapa library dan font dari CDN/internet. Fitur yang memerlukan library tersebut membutuhkan koneksi internet.
- Ekspor video melalui `MediaRecorder` dan pemrosesan video berat bisa berbeda dukungannya antarversi Android/WebView. Build APK tidak otomatis menjamin semua fitur ekspor berjalan di setiap perangkat.
