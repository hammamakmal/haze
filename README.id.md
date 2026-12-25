# Haze

[English](README.md) | Bahasa Indonesia

Haze mengubah notch Mac kamu menjadi pemutar musik kecil dengan lirik, riwayat clipboard, serta notifikasi volume, kecerahan, dan baterai. Haze gratis, tanpa iklan, akun, atau langganan.

**[Unduh Haze](https://github.com/hammamakmal/haze/releases/latest)** untuk macOS 26 atau lebih baru.

> **Apple belum memeriksa aplikasi ini.** macOS menampilkan peringatan saat pertama kali dibuka. Untuk membukanya, buka **Pengaturan Sistem → Privasi & Keamanan**, lalu klik **Tetap Buka**. Lihat [semua langkah](#unduh-dan-buka).

![Pemutar Haze di notch](images/player.id.png)

## Fitur

- **Musik:** mengontrol lagu di Spotify, Apple Music, browser, atau file audio milikmu, lengkap dengan sampul, gelombang audio, dan lirik.
- **Clipboard:** menyimpan yang kamu salin, hanya di Mac ini, setelah kamu mengaktifkannya. Ada juga snippet dan pintasan.
- **Notifikasi:** menampilkan perubahan volume, kecerahan, pengisi daya, dan headphone.
- **Pemutar Layar Terkunci (eksperimental):** menampilkan pemutar, lirik, dan widget saat Mac terkunci. Fitur ini nonaktif sampai kamu mengaktifkannya.
- **Bahasa Inggris dan Indonesia**, di Pengaturan → Umum → Bahasa.

![Riwayat clipboard di notch](images/clipboard.id.png)

## Yang dibutuhkan

- macOS 26 atau lebih baru.
- Mac dengan chip Apple atau prosesor Intel. Haze baru diuji di satu MacBook Pro dengan chip Apple dan macOS 27.3. Mac Intel tidak bisa memakai macOS di atas versi 26. Dukungan Intel dan macOS 26 disertakan, tetapi keduanya belum diuji.
- Notch tidak wajib. Layar lain mendapat panel ringkas di bagian atas.

## Unduh dan buka

1. Unduh **Haze-0.6.1.dmg** dari [Releases](https://github.com/hammamakmal/haze/releases/latest).
2. Buka file itu, lalu seret **Haze** ke **Aplikasi**.
3. Buka Haze dari Aplikasi. macOS memberi tahu bahwa Haze tidak bisa diverifikasi. Klik **Selesai**, jangan Pindahkan ke Tong Sampah.
4. Buka **Pengaturan Sistem → Privasi & Keamanan**, gulir ke pesan tentang Haze, lalu klik **Tetap Buka**.
5. Konfirmasi dengan kata sandi atau Touch ID, lalu klik **Buka**.

Langkah 3 sampai 5 diperlukan sekali untuk setiap versi yang kamu unduh. Nama tombol bisa sedikit berbeda di Mac kamu.

**Kenapa ada peringatan?** Apple hanya memeriksa aplikasi dari pengembang yang membayar program tahunannya. Haze tidak ikut program itu, jadi Apple belum memeriksa aplikasi ini. Buka hanya jika kamu percaya sumbernya. Kamu tidak perlu mematikan Gatekeeper atau menjalankan perintah di Terminal. Jika macOS menyebut Haze berisi malware atau rusak, jangan dibuka. Hapus, lalu unduh lagi dari halaman ini.

Untuk memastikan unduhanmu asli, jalankan `shasum -a 256 ~/Downloads/Haze-0.6.1.dmg` di Terminal. Hasil untuk versi 0.6.1 harus:

```text
ac772cd0ec0646a45a1c85c264c573b57507ad76f52353edba6bc27ac9d1622e
```

## Izin

Haze tetap berjalan tanpa izin ini. macOS baru bertanya saat kamu memakai fiturnya.

| Izin | Kegunaan |
| --- | --- |
| Aksesibilitas | Menempel item clipboard ke aplikasi yang sedang dipakai. Tanpa izin ini, Haze menyalin dan kamu menekan ⌘V. |
| Tempelkan dari App Lainnya | Membaca yang kamu salin, setelah Clipboard diaktifkan |
| Automasi | Mengontrol Spotify, Music, atau pemutar di browser, jika kamu memilihnya |
| Perekaman audio sistem | Menggerakkan gelombang dari suara asli, jika Ikuti Audio Aplikasi aktif. Suara tidak disimpan atau dikirim. |
| Fokus | Widget Fokus di Layar Terkunci |
| File | Menyimpan tangkapan layar baru di Clipboard, jika kamu mengaktifkannya |

Setelah pembaruan, macOS bisa menganggap Haze sebagai aplikasi baru karena tidak memiliki tanda tangan pengembang Apple. Kamu mungkin perlu memberi izin lagi. Jika tombol izin sudah aktif tetapi tidak bekerja, hapus Haze dari daftar itu di Privasi & Keamanan, lalu tambahkan lagi.

## Privasi

Haze tidak memiliki server, analitik, atau pelacakan. Jika pencarian lirik diaktifkan, judul lagu dan nama artis dikirim ke lrclib.net. Lihat [PRIVACY.id.md](PRIVACY.id.md) untuk semua yang keluar dari Mac kamu.

## Layar Terkunci dan bagian macOS yang tidak resmi

Haze memakai bagian macOS yang tidak didokumentasikan atau didukung Apple untuk aplikasi lain: **SkyLight** untuk menampilkan pemutar di atas Layar Terkunci, **MediaRemote** untuk membaca lagu yang diputar, dan **DisplayServices** untuk membaca kecerahan. Pembaruan macOS bisa membuatnya berhenti bekerja kapan saja.

- Haze tidak bisa membuka kunci Mac dan tidak membaca kata sandimu.
- Selama pemutar Layar Terkunci aktif, orang di dekat Mac bisa melihat lagu dan widget serta mengontrol pemutaran.
- Fitur ini nonaktif untuk pengguna baru. Matikan lagi di Pengaturan → Layar Terkunci.
- Jika Haze terhenti pada percobaan pertama, fitur ini mati sendiri.

## Batasan

- Pembaruan tidak otomatis. Lihat versi baru di [Releases](https://github.com/hammamakmal/haze/releases).
- Tidak semua lagu memiliki lirik, dan lirik bisa berasal dari versi lagu yang lain.
- Aplikasi Spotify tidak mengizinkan Haze memilih ulang satu lagu.
- File riwayat clipboard tidak dienkripsi terpisah. Hanya akun Mac kamu yang bisa membukanya. Tambahkan aplikasi sensitif ke daftar pengecualian.
- Hanya satu Haze yang bisa terbuka pada satu waktu.

## Hapus Haze

1. Di Pengaturan → Umum, matikan **Buka saat Masuk**. Di Pengaturan → Clipboard, kamu bisa menghapus riwayat.
2. Klik kanan notch yang terbuka, lalu pilih **Keluar dari Haze**.
3. Pindahkan Haze dari Aplikasi ke Tong Sampah.
4. Untuk menghapus datanya juga, pilih **Buka → Buka Folder** di Finder dan hapus ini jika ada:
   - `~/Library/Application Support/local.haze.notch` (riwayat clipboard dan snippet)
   - `~/Library/Preferences/local.haze.notch.plist` (pengaturan)
   - `~/Library/Caches/local.haze.notch`
5. Hapus Haze dari daftar di Pengaturan Sistem → Privasi & Keamanan.

## Pertanyaan dan masalah

Buat [issue](https://github.com/hammamakmal/haze/issues). Issue bersifat publik, jadi jangan sertakan data pribadi seperti isi clipboard.

## Lisensi

Haze gratis dipakai. Lihat [LICENSE](LICENSE) dan [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Haze tidak terhubung dengan Apple, Spotify, Google, LRCLIB, atau Musixmatch. Nama-nama itu milik pemiliknya.
