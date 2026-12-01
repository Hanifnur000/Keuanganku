# Keuanganku: cara membuat dan memperbarui APK

Semua langkah bisa dilakukan lewat browser, tanpa Android Studio.

## Sekali saja (pemasangan awal)
1. Buat akun di github.com, lalu buat repositori **publik** bernama `keuanganku`. Yang publik hanya kode aplikasi; data keuangan Anda tetap di HP.
2. Di repositori: **Add file > Upload files**, lalu unggah seluruh isi folder ini (`www`, `package.json`, `capacitor.config.json`, `.github`). Jika folder `.github` tidak ikut terunggah, pilih **Add file > Create new file**, isi nama `.github/workflows/build-apk.yml`, lalu tempel isi berkas `build-apk.yml`.
3. Buka **Settings > Secrets and variables > Actions > New repository secret**. Nama: `KEYSTORE_B64`. Isi: seluruh teks dari berkas `RAHASIA_keystore_base64.txt`. Jangan unggah berkas itu ke repositori, dan simpan baik-baik: kunci ini memastikan update bisa menimpa aplikasi lama.
4. Buka tab **Actions > Build APK > Run workflow**. Tunggu sekitar 5 sampai 10 menit.
5. Buka tab **Releases** (sisi kanan halaman repositori), unduh `Keuanganku-1.0.0.apk` dari HP, lalu buka berkas itu. Izinkan "pasang dari sumber ini" bila diminta.

## Memperbarui aplikasi
1. Ubah `www/index.html` (atau minta Claude membuatkan versi barunya), lalu **naikkan angka versi** pada baris `var APP_VER="1.0.0";`, misalnya menjadi `1.1.0`.
2. Simpan (commit) di GitHub. Build berjalan otomatis dan membuat rilis baru.
3. Di aplikasi: tab **Excel/CSV > Pengaturan & update aplikasi**, isi `namaanda/keuanganku`, tekan **Cek update**, unduh APK baru, lalu buka untuk memperbarui. Data tidak hilang karena tanda tangan aplikasi sama.
