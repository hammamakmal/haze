# Privasi

[English](PRIVACY.md) | Bahasa Indonesia

Haze tidak memiliki server, akun, analitik, iklan, atau laporan error otomatis. Pengembang tidak menerima apa pun dari Mac kamu.

## Yang keluar dari Mac

| Tujuan | Isi | Kapan |
| --- | --- | --- |
| lrclib.net | Judul dan artis lagu, serta nama dan versi Haze. Untuk video, ini bisa berupa judul dan artis yang diambil dari nama videonya. | Hanya jika kamu memilih Aktifkan untuk lirik di perkenalan, menyalakan Cari Otomatis di LRCLIB, atau mengeklik Cari di LRCLIB |
| i.scdn.co (Spotify) | Permintaan sampul lagu yang diputar | Hanya jika kamu memilih Spotify sebagai sumber di Haze |

Seperti semua situs web, layanan itu bisa melihat alamat IP kamu. LRCLIB dan Spotify mengelolanya dengan aturan mereka sendiri. Haze tidak menyimpan cookie atau cache untuk permintaan ini.

Jika Kontrol Pemutar Web aktif, Haze memakai tab YouTube Music atau Spotify yang sudah terbuka di browser. Haze membaca lagu, tombol, dan lirik yang terlihat di sana, lalu menekan tombol saat kamu mengekliknya di Haze. Alamat tab hanya diperiksa untuk menemukan kedua situs itu, tidak disimpan atau dikirim.

## Yang tetap di Mac

- **Riwayat clipboard dan snippet**, hanya setelah Clipboard diaktifkan. Lokasinya `~/Library/Application Support/local.haze.notch/Clipboard`. Hanya akun Mac kamu yang bisa membukanya, tetapi file itu tidak dienkripsi terpisah. Salinan yang ditandai rahasia oleh aplikasinya dilewati secara bawaan. File riwayat yang rusak disimpan di samping yang baru dan tidak ikut terhapus oleh Hapus Riwayat.
- **Pengaturan**, di `~/Library/Preferences/local.haze.notch.plist`. Isinya termasuk lagu yang kamu simpan sebagai favorit di Haze dan waktu lirik yang kamu ubah, dengan judul dan artisnya.
- **Audio** untuk gelombang diproses di memori dan tidak disimpan atau dikirim.
- **Teks di gambar yang disalin** dikenali di Mac kamu.

Untuk menghapus semuanya, ikuti "Hapus Haze" di [README](README.id.md).

Ada pertanyaan? Buat [issue](https://github.com/hammamakmal/haze/issues). Issue bersifat publik.
