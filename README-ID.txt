AUTO BODY ACADEMY — BUILD APK ONLINE (TANPA ANDROID STUDIO DI PC)

Paket ini menggunakan GitHub Actions untuk menjalankan Android SDK dan Gradle di komputer cloud GitHub.
Aplikasi web disimpan di folder www dan dibundel ke APK sebagai aset lokal. Setelah APK terpasang,
menu materi dan kuis dapat dibuka tanpa internet, selama fitur aplikasi tidak ditambahkan ketergantungan online.
Koneksi internet tetap diperlukan saat proses build cloud untuk mengunduh dependensi.

LANGKAH:
1. Buat akun GitHub dan login.
2. Buat repository baru, misalnya auto-body-academy. Untuk menjaga kode tidak mudah diakses publik,
   pilih Private.
3. Ekstrak ZIP ini di komputer.
4. Buka repository GitHub, pilih Add file > Upload files.
5. Unggah ISI folder proyek ini (termasuk folder tersembunyi .github). Pastikan file
   .github/workflows/build-apk.yml ikut terunggah. Commit changes ke branch main.
6. Buka tab Actions pada repository.
7. Pilih workflow "Build Auto Body Academy APK".
8. Klik Run workflow > Run workflow. Jika workflow tidak muncul, pastikan file workflow
   sudah berada tepat di .github/workflows/build-apk.yml dan Actions diaktifkan.
9. Tunggu job selesai dengan tanda hijau. Buka hasil run, turun ke bagian Artifacts,
   lalu unduh auto-body-academy-debug-apk.
10. Ekstrak ZIP artifact. Di dalamnya ada app-debug.apk. Pindahkan ke HP dan instal.

CATATAN PENTING:
- Ini menghasilkan DEBUG APK untuk uji coba/pemasangan langsung, bukan release APK untuk distribusi resmi.
- APK debug ditandatangani dengan debug key sementara milik runner. Build berikutnya bisa memakai
  tanda tangan berbeda, sehingga mungkin perlu uninstall versi lama sebelum memasang hasil build baru.
- Untuk distribusi jangka panjang, buat RELEASE APK dengan keystore milik sendiri dan simpan
  keystore serta password secara rahasia. Jangan unggah keystore ke repository.
- APK dapat berjalan offline karena www/index.html dikemas sebagai aset lokal. Build cloud tetap
  membutuhkan internet untuk mengunduh paket Node/Gradle/Android.
- APK tidak kebal pembongkaran. Obfuscation hanya mempersulit pembacaan kode; jangan menyimpan
  rahasia atau data sensitif di HTML/JavaScript.

ID aplikasi: com.mfauzan.autobodyacademy
Nama aplikasi: Auto Body Academy
Pembuat: M.fauzan al.qosim f (ditampilkan di menu About aplikasi)
