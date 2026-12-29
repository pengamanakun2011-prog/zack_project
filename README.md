# GameHelper Pro (Android Studio Project)

Proyek awal (starter project) **Android Kotlin + Jetpack Compose** untuk aplikasi bantuan game dengan fitur:
- **Game Space**: Profil per game (refresh rate, batas FPS, resolusi, skala warna) & auto-revert saat keluar.
- **Alat di dalam game (Floating Overlay)**: Tombol bulat melayang untuk memantau suhu/FPS, peringatan HP panas, ping checker, crosshair, timer, pembersih latar, blokir notifikasi (DND), dan pemicu screenshot.
- **Suara Game & Tekstur Ringan**: Equalizer per game (`android.media.audiofx.Equalizer`) dan catatan mode tekstur retro/piksel untuk perangkat yang mendukung driver/ANGLE/Game Mode.
- **Game Lab**: Tes layar sentuh (grid titik mati/dead zone, multi-touch, estimasi touch sampling rate Hz, deteksi sentuhan hantu) dan simpan profil sentuh per game.
- **Shizuku / Root / Wireless Debugging**: `PrivilegeManager.kt` untuk menjalankan perintah sistem (`wm size`, `settings put system peak_refresh_rate`, dll.) hanya atas persetujuan pengguna, plus fungsi revert.

## Cara Build Menjadi File `.apk`
1. Ekstrak file zip ini.
2. Buka folder `GameHelperPro` menggunakan **Android Studio** (versi terbaru, disarankan Jellyfish / Ladybug ke atas).
3. Tunggu proses **Gradle Sync** selesai (membutuhkan koneksi internet untuk mengunduh dependensi AndroidX, Compose, dan Shizuku API).
4. Jika menggunakan fitur Shizuku, pastikan aplikasi **Shizuku** terpasang dan aktif di HP target (lewat Wireless Debugging atau Root).
5. Klik menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. File `app-debug.apk` akan tersedia di `app/build/outputs/apk/debug/`.

## Catatan Penting Izin (Permissions)
Seluruh izin yang kamu cantumkan sudah dideklarasikan di `AndroidManifest.xml`, dengan catatan:
- **`RECORD_AUDIO` / `foregroundServiceType="microphone"`**: Hanya diperlukan jika kamu ingin menangkap audio internal/mikrofon atau visualizer suara. Untuk fitur EQ biasa, izin ini opsional.
- **`SYSTEM_ALERT_WINDOW`**: Wajib untuk tombol bulat melayang & crosshair di atas game.
- **`FOREGROUND_SERVICE_MEDIA_PROJECTION`**: Wajib untuk fitur screenshot dari dalam game.
- **`moe.shizuku.manager.permission.API_V23`**: Untuk komunikasi dengan Shizuku.
- **Izin Iklan (`AD_ID`, `AdServices`) & Google Play (`BILLING`, `CHECK_LICENSE`)**: Hanya aktif jika kamu menghubungkan SDK AdMob dan Play Billing asli. Jika tidak digunakan, hapus dari `AndroidManifest.xml` sebelum rilis ke Play Store.
- **Biometrik (`USE_BIOMETRIC`, `USE_FINGERPRINT`)**: Untuk mengunci profil/pengaturan sensitif (opsional).
- **Keterbatasan Sistem**: Android modern membatasi modifikasi tekstur game pihak ketiga dan penutupan paksa proses aplikasi lain tanpa akses Root/Shizuku. Hasil akhir dapat berbeda tergantung merek HP, versi Android, dan proteksi anti-cheat game.

## Cara Build `.apk` Langsung dari HP (Pakai GitHub Actions)
1. Ekstrak file zip ini di HP (misalnya pakai aplikasi ZArchiver atau Files).
2. Buat akun / login ke **github.com** di browser HP, lalu buat repository baru (misal `GameHelperPro`).
3. Upload semua isi folder `GameHelperPro` (termasuk folder tersembunyi `.github/workflows/build-apk.yml`) ke repository tersebut.
4. Buka tab **Actions** di repository GitHub kamu.
5. Pilih workflow **Build Android APK**, lalu tunggu proses build selesai (biasanya 2–5 menit).
6. Setelah muncul centang hijau, ketuk hasil build tersebut dan unduh **GameHelperPro-debug-apk** di bagian **Artifacts**, ekstrak, lalu pasang `app-debug.apk` di HP kamu.
