# WargaHub P06

Praktikum 06 Pemrograman Mobile: **WargaHub dengan Jetpack Compose, Material 3, Autentikasi, Otorisasi, Permissions, dan Privasi**.

| Identitas | Keterangan |
| --- | --- |
| Nama | Resdhika Rifki Julion Tieono |
| NIM | 240104040134 |
| Kelas | TI24A |
| Mata kuliah | Praktikum Pemrograman Mobile |
| Dosen pengampu | Muhayat, M.IT |
| Proyek / package | `WargaHubP06` / `id.antasari.p06.wargahub` |
| Versi aplikasi | 1.0 (versionCode 1) |

> WargaHub P06 adalah **MVP lokal untuk pembelajaran** pada satu perangkat. Akun yang dipakai adalah akun demo, bukan identitas warga terverifikasi. Aplikasi tidak terhubung ke server dan bukan layanan kelurahan produksi. Status laporan (BARU, DIPROSES, SELESAI) adalah simulasi di database lokal.

## Fitur

- Halaman depan dengan penjelasan aplikasi dan dialog privasi.
- Login email dan kata sandi dengan tampil/sembunyi sandi, indikator memeriksa akun, dan pesan galat netral.
- Empat tab setelah login: **Beranda**, **Laporan**, **Layanan**, **Akun**.
- Laporan: tambah, ubah, hapus (dengan konfirmasi), rincian, pencarian judul/lokasi, filter status, dan reset.
- Petugas menaikkan status BARU → DIPROSES → SELESAI (tidak bisa mundur).
- Layanan: empat kartu panduan lokal yang membuka dialog bantuan.
- Akun: tema gelap, urutan ID, notifikasi opsional, tombol uji notifikasi, pintasan setelan notifikasi sistem, teks privasi, dan logout.
- Material Design 3: `ColorScheme` terang/gelap, `Typography`, `Shapes`, `Card`, `OutlinedTextField`, `NavigationBar`, dan `AlertDialog`.

## Akun fixture

| Email | Nama | Peran |
| --- | --- | --- |
| `nadia@demo.local` | Nadia | WARGA |
| `raka@demo.local` | Raka | WARGA |
| `petugas@demo.local` | Petugas Demo | PETUGAS |

Kata sandi ketiga akun: `Warga#062026`. Ini kredensial fixture yang sengaja diketahui untuk pengujian, bukan rahasia dan bukan akun produksi. Peran berasal dari daftar akun yang diverifikasi, bukan dipilih pengguna.

## Hak akses

| Operasi | Warga | Petugas demo |
| --- | --- | --- |
| Membaca | Hanya milik sendiri | Semua laporan |
| Membuat | Boleh (`ownerId` dari sesi) | Tidak boleh |
| Mengubah isi / menghapus | Hanya milik sendiri berstatus BARU | Tidak boleh |
| Menaikkan status | Tidak boleh | BARU → DIPROSES → SELESAI |
| Tanpa sesi | Semua akses Repository ditolak | Semua akses Repository ditolak |

Pemeriksaan dilakukan di `ReportRepository` dan di SQL DAO (`WHERE ownerId` dan `status`), bukan hanya dengan menyembunyikan tombol.

## Arsitektur

```
Compose UI  ->  ViewModel (StateFlow)  ->  Repository (Policy + sesi)  ->  DAO / Room
```

| Lapisan | File |
| --- | --- |
| Domain | `domain/Models.kt` (`Role`, `Status`, `Draft`, `Validation`, `Policy`, `AccessDenied`) |
| Keamanan | `security/DemoAccounts.kt` (verifier PBKDF2-HMAC-SHA256), `security/AuthRepository.kt` (sesi di memori, `Mutex`) |
| Data | `data/ReportEntity.kt`, `ReportDao.kt`, `WargaDatabase.kt`, `ReportRepository.kt`, `Preferences.kt` |
| Platform | `platform/Notifier.kt` |
| UI | `ui/ViewModels.kt`, `Components.kt`, `AuthScreens.kt`, `HomeAndServices.kt`, `ReportsScreen.kt`, `FormAndDetail.kt`, `AccountScreen.kt`, `AppNavigation.kt`, `ui/theme/Theme.kt` |
| Aplikasi | `WargaHubApp.kt`, `MainActivity.kt` |

Alur sesi: login memverifikasi sandi di `Dispatchers.Default`, lalu sesi disimpan hanya di memori. Sesi dan kata sandi tidak dipulihkan setelah proses berakhir, sehingga login ulang diperlukan. Logout tidak menghapus laporan.

Alur permission: izin `POST_NOTIFICATIONS` diminta setelah pengguna memilih fitur notifikasi di tab Akun dan membaca penjelasannya. Menolak tidak menghalangi fitur laporan. Notifikasi hanya berisi teks umum, `PendingIntent` immutable, dan visibility secret.

## Konfigurasi build

| Komponen | Nilai |
| --- | --- |
| Android Gradle Plugin | 8.13.1 |
| Kotlin dan plugin Compose | 2.2.21 |
| KSP | 2.3.12 |
| Compose BOM | 2025.10.01 |
| Room 3 (`androidx.room3`) | 3.0.3, dengan `sqlite-framework` 2.7.1 |
| Navigation Compose / Lifecycle / Activity | 2.9.5 / 2.9.4 / 1.11.0 |
| compileSdk / targetSdk / minSdk | 36 / 36 / 26 |
| JVM target | 17 |
| Gradle Wrapper pada proyek ini | 8.14.9 (modul menyebut 8.13) |
| JDK yang dipakai | JetBrains Runtime 21.0.11 |

## Cara build dan menjalankan

Dari root proyek (PowerShell):

```powershell
.\gradlew.bat assembleDebug            # APK: app\build\outputs\apk\debug\app-debug.apk
.\gradlew.bat testDebugUnitTest        # unit test + Repository + Compose host (Robolectric)
.\gradlew.bat assembleDebugAndroidTest # kompilasi test UI (belum menjalankan di perangkat)
.\gradlew.bat connectedDebugAndroidTest # test UI di emulator/HP yang menyala
.\gradlew.bat lintDebug
```

Pasang ke perangkat: `adb install -r app\build\outputs\apk\debug\app-debug.apk`.

Syarat: JDK 17 atau 21 (dengan `javac`), Android SDK Platform 36 dan Build Tools 36.0.0, serta internet untuk sinkronisasi Gradle awal dan unduhan runtime Robolectric. File `local.properties` bersifat lokal dan tidak boleh di-commit.

## Pengujian

| Jenis | Hasil |
| --- | --- |
| Build debug (`assembleDebug`) | Berhasil |
| `testDebugUnitTest` | **15 dari 15 lulus**: PolicyAndValidationTest 5, RepositoryTest 6, ComposeHostTest 4 (Robolectric API 34 di host) |
| `connectedDebugAndroidTest` (`NavigationUiTest`) | **Belum dijalankan** |
| `lintDebug` | **Belum dijalankan** |
| Uji manual M01–M28 | Lihat tabel di bawah |

Lingkungan uji manual: emulator `sdk_gphone64_x86_64`, **Android API 37**, layar 1080x2400, tanggal uji 16 Desember 2026.

### Bukti skenario M01–M28

Seluruh gambar ada di folder [`screenshots/`](screenshots). Gambar bertanda "gabungan" memuat beberapa screenshot nyata berdampingan.

| ID | Skenario | Bukti | Status |
| --- | --- | --- | --- |
| M01 | Depan dan privasi | `M01_depan_dan_privasi.png` | Lulus |
| M02 | Login salah | `M02_login_salah.png` | Lulus |
| M03 | Login benar | `M03_login_benar_nadia.png` | Lulus |
| M04 | Navigasi empat tab dan panduan | `M04_navigasi_empat_tab_panduan_layanan.png` | Lulus |
| M05 | Awal kosong | `M05_awal_kosong.png` | Lulus |
| M06 | Validasi per field | `M06_validasi_per_field.png` | Lulus |
| M07 | Tambah dua laporan | `M07_tambah_dua_laporan.png` | Lulus |
| M08 | Cari, filter, reset | `M08_cari_filter_reset.png` (gabungan) | Lulus |
| M09 | Ubah laporan | `M09_ubah_laporan.png` (gabungan) | Lulus |
| M10 | Hapus lalu batal | `M10_hapus_batal.png` (gabungan) | Lulus |
| M11 | Hapus dikonfirmasi | `M11_hapus_konfirmasi.png` (gabungan) | Lulus |
| M12 | Akun warga lain | `M12_akun_warga_lain.png` (UI + RepositoryTest) | Lulus |
| M13 | Peran petugas | `M13_role_petugas.png` (UI + RepositoryTest) | Lulus |
| M14 | Status naik dua kali | `M14_status_naik_dua_kali.png` (gabungan) | Lulus |
| M15 | Pemilik setelah diproses | `M15_pemilik_setelah_proses.png` (UI + RepositoryTest) | Lulus |
| M16 | Logout, Back, buka ulang | `M16_logout_back_buka_ulang.png` (gabungan) | Lulus |
| M17 | Force stop dan buka ulang | `M17_force_stop_buka_ulang.png` (gabungan) | Lulus |
| M18 | Tema, urutan, rotasi, buka ulang | `M18_tema_urutan_rotasi_buka_ulang.png` (gabungan) | Lulus |
| M19 | Izin ditunda dan ditolak | `M19_izin_ditunda_ditolak.png` (gabungan) | Lulus |
| M20 | Izin diizinkan, notifikasi umum | `M20_izin_diizinkan_notifikasi_umum.png` (gabungan) | Lulus |
| M21 | Izin dicabut | `M21_izin_dicabut.png` (gabungan) | Lulus, dengan catatan |
| M22 | API 26–32 | Tidak ada | **Belum Diuji** |
| M23 | Rotasi, keyboard, font besar | `M23_rotasi_keyboard_font_besar.png` (gabungan) | Lulus |
| M24 | Ketukan berulang | `M24_ketukan_berulang.png` (gabungan) | Lulus, dengan catatan |
| M25 | Akses ID tidak sah | `M25_akses_id_tidak_sah.png` (laporan test) | Lulus |
| M26 | Privasi | `M26_privasi_manifest_log_prefs.png` | Lulus |
| M27 | Tanpa internet | `M27_tanpa_internet.png` (gabungan) | Lulus |
| M28 | Aksesibilitas | `M28_aksesibilitas_font_besar_dua_tema.png` (gabungan) | **Sebagian** |

### Catatan hasil uji

- **M21:** setelah izin notifikasi dicabut lewat setelan sistem, Android menghentikan proses aplikasi. Sesi hilang dan aplikasi terbuka ulang di halaman depan tanpa crash. Status izin terbarui dan CRUD tetap berfungsi.
- **M22:** belum diuji karena emulator yang tersedia hanya API 37. Kompatibilitas API 26–32 belum diverifikasi.
- **M24:** ketukan lewat `adb` tidak benar-benar serentak. Lima ketukan Simpan menghasilkan satu record, dan total laporan konsisten. Tombol hapus dan status tidak diuji dengan cara ini.
- **M26:** pada Logcat seluruh perangkat, email demo muncul dari `adbd` yang mencatat perintah otomasi penguji. Log proses aplikasi berisi 0 kemunculan sandi, email, atau judul laporan. Manifest hanya meminta `POST_NOTIFICATIONS` dan tidak ada `INTERNET`.
- **M28:** font 1.5x pada tema terang dan gelap serta pohon aksesibilitas telah diperiksa. TalkBack di emulator tidak stabil (TTS belum siap), sehingga pembacaan TalkBack **belum terbukti**.
- Judul beberapa data uji (B-001 dan A-004) tersimpan sebagai "Drainage" karena autocorrect keyboard emulator. Data tetap fiktif dan tidak memengaruhi hasil.
- Perangkat fisik belum dipakai. Semua uji manual dilakukan di emulator.
- Checklist modul 8.2 yang belum dikerjakan: uji oleh satu pengguna lain (tambah–cari–rincian) dan satu temuan usability yang diperbaiki.

## Privasi dan keamanan

- Tidak ada izin `INTERNET`, kamera, kontak, lokasi, atau galeri. Satu-satunya izin adalah `POST_NOTIFICATIONS` (opsional).
- Laporan disimpan di database privat aplikasi (`wargahub-p06.db`). Tema, urutan, dan pilihan notifikasi disimpan di SharedPreferences. Kata sandi, sesi, dan peran tidak disimpan.
- Backup dinonaktifkan (`allowBackup=false` dan `data_extraction_rules.xml`).
- Gunakan data fiktif dan jangan menulis NIK, alamat rinci, atau data sensitif.

## Keterbatasan

- Autentikasi memakai fixture lokal (salt dan verifier publik), bukan rancangan autentikasi produksi. Layanan nyata memerlukan identitas terverifikasi dan otorisasi di server.
- Penyimpanan privat bukan enkripsi database dan bukan pengganti otorisasi server.
- Tidak ada registrasi, reset kata sandi, backend, multi-perangkat, kamera, GPS, atau sinkronisasi.
- Tidak ada migrasi dari data P05. P06 memakai database baru.
- Teks UI ditulis langsung di composable (bahasa Indonesia), belum dipindah ke string resources.

## Struktur repositori

```
WargaHubP06/
  app/
    schemas/                 # skema Room hasil ekspor (1.json)
    src/main/                # kode produksi, resource, Manifest
    src/test/                # PolicyAndValidationTest, RepositoryTest, ComposeHostTest
    src/androidTest/         # NavigationUiTest
  docs/                      # dokumentasi tambahan (hasil-uji.md dan debugging.md belum dibuat)
  screenshots/               # bukti M01-M28
  gradle/ gradlew gradlew.bat
  README.md
```

## Referensi

Modul Praktikum 06 Pemrograman Mobile, *WargaHub dengan Jetpack Compose: Autentikasi, Otorisasi, Permissions dan Privasi*, disusun oleh Muhayat, M.IT, Program Studi Teknologi Informasi UIN Antasari Banjarmasin (2026).
