# H PDF — Android project

Proyek Android Studio untuk membungkus H-PDF menjadi aplikasi Android berbasis WebView, dengan penyesuaian tampilan ponsel dan build APK otomatis melalui GitHub Actions.

## Menghasilkan `H-PDF.apk` melalui GitHub Actions

1. Ekstrak ZIP proyek ini.
2. Buat repository baru di GitHub.
3. Unggah seluruh isi folder `H-PDF-Android` ke **root** repository tersebut. Pastikan folder tersembunyi `.github/workflows` ikut terunggah; file workflow harus berada di `.github/workflows/android-apk.yml` pada root repository.
4. Pastikan file `settings.gradle`, `build.gradle`, `app/`, dan `.github/` berada langsung di root repository. Pastikan branch utama bernama `main` atau `master`, lalu buka tab **Actions** di repository.
5. Workflow **Build H-PDF APK** akan berjalan otomatis setelah push. Untuk menjalankan manual, buka workflow tersebut lalu pilih **Run workflow**.
6. Setelah status workflow **sukses**, buka hasil run workflow, gulir ke bagian **Artifacts**, lalu unduh artifact **H-PDF.apk**.
7. Ekstrak file ZIP artifact yang diunduh. Di dalamnya terdapat file **H-PDF.apk** yang dapat dipindahkan ke perangkat Android dan dipasang.

> Build otomatis menghasilkan APK debug yang dapat dipasang untuk pengujian. Jika Android menampilkan peringatan, izinkan pemasangan aplikasi dari sumber yang digunakan untuk membuka APK.

## Build lokal dengan Android Studio

1. Buka folder `H-PDF-Android` melalui Android Studio.
2. Tunggu Gradle Sync dan pemasangan Android SDK 35 jika diminta.
3. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. APK debug tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Penyesuaian layar

- Layout responsif untuk ponsel kecil dan besar.
- Mengikuti lebar viewport, area aman status/navigation bar, dan tinggi layar dinamis.
- Toolbar dan kartu halaman menyesuaikan lebar; area pembaca memakai tinggi layar yang tersedia.
- Orientasi portrait/landscape mengikuti perangkat.

## Catatan

- File PDF diproses di perangkat/browser WebView; tidak dikirim ke server oleh pembungkus ini.
- Pemilihan PDF/JPG/PNG memakai Android file picker.
- Build APK belum dijalankan di lingkungan pembuat. GitHub Actions akan mengompilasi proyek saat workflow dijalankan di repository GitHub.
