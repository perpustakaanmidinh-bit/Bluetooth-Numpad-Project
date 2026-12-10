# Bluetooth Numpad (Android HID Device)

Aplikasi keyboard numerik virtual Android (Kotlin, minimum Android 9 / API 28) yang menggunakan **Bluetooth HID Device Profile** (`BluetoothHidDevice`) agar HP Android terbaca oleh laptop Windows sebagai keyboard numpad Bluetooth tanpa aplikasi tambahan di Windows, tanpa WiFi, dan tanpa kabel USB.

## Build APK Otomatis via GitHub Actions

1. Ekstrak file ZIP project ini, lalu unggah (upload) seluruh isinya ke repository baru di **GitHub** (pastikan folder `.github/workflows/build.yml` ikut terunggah).
2. Buka tab **Actions** pada repository GitHub Anda.
3. Workflow **Build Android APK** akan berjalan otomatis (atau klik **Run workflow** jika memilih `workflow_dispatch`).
4. Setelah workflow selesai dengan status centang hijau, buka halaman run tersebut dan unduh artifact **`Bluetooth-Numpad-APK`** yang berisi file `.apk`.
5. Kirim file `.apk` ke HP Android Anda, izinkan instalasi dari sumber tidak dikenal jika diminta, lalu instal.

## Cara Menghubungkan ke Laptop Windows

1. Aktifkan Bluetooth di HP Android dan laptop Windows.
2. Pasangkan (pair) kedua perangkat melalui **Pilih / Pair** di aplikasi atau menu Bluetooth Windows.
3. Setelah terhubung sebagai perangkat HID, buka Excel, Word, browser, atau aplikasi kasir di Windows dan mulai menekan tombol angka.
4. Jika angka tidak muncul saat tombol `0–9` ditekan, tekan tombol **Num** (`NumLock`) untuk mengaktifkan mode numpad di Windows.

## Catatan Kompatibilitas

- Tidak semua HP Android mendukung peran **Bluetooth HID Device** pada firmware/hardware-nya meskipun menjalankan Android 9+. Jika perangkat tidak mendukung, aplikasi akan menampilkan status tidak didukung dan tidak mengklaim koneksi berhasil.
- Proses build APK di sini dilakukan melalui cloud GitHub Actions; hasil APK baru tersedia setelah workflow GitHub Actions selesai dijalankan.
