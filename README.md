# MyTestingApp

Proyek latihan Android (Java) untuk mencoba pengujian dan debugging.

## Yang bisa dicoba

- Jalankan dalam mode **Debug**, lalu tekan **Set Nilai**. Aplikasi berhenti dengan `IndexOutOfBoundsException`.
- Pasang *breakpoint* di perulangan pada `onClick`, lalu cari penyebabnya.

## Isi proyek

- `MainActivity.java`: perulangan daftar nama dan `AsyncTask` yang berjalan lama

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 5.0 (API 21) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyTestingApp.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyTestingApp
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Penyebab kesalahannya adalah batas perulangan `i<=names.size()`. Perbaiki menjadi `i<names.size()`.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
