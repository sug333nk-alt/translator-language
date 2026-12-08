# Sambung Bahasa — Penerjemah Percakapan Indonesia ⇄ Hindi

Aplikasi web satu file (`index.html`) untuk percakapan dua arah antara penutur Indonesia dan warga lokal berbahasa Hindi / Bagheli / Hinglish (dibuat untuk area Singrauli, Madhya Pradesh). Dirancang untuk dioperasikan dari HP.

## Fitur

| Fitur | Keterangan |
|---|---|
| Mic ketuk-kirim | Ketuk mic → ucapan diketik langsung ke kotak teks → ketuk lagi → dikirim untuk diterjemahkan. Tombol **Batal** untuk membuang rekaman. |
| Deteksi bahasa otomatis | Input Indonesia diterjemahkan ke Hindi, input Hindi/Bagheli/Hinglish diterjemahkan ke Indonesia. |
| Teks asli + terjemahan + romanisasi | Hindi ditulis dalam Devanagari beserta cara baca huruf latin. |
| Tombol suara per kalimat | "Dengar ID" dan "सुनिए HI" untuk memperdengarkan kalimat dalam bahasa pilihan. |
| Suara otomatis | Terjemahan langsung dibacakan (konsep juru bahasa simultan). |
| Mode hadap-hadapan | Panel atas diputar 180° untuk lawan bicara di seberang meja. |
| Layar besar | Menampilkan kalimat Hindi satu layar penuh untuk ditunjukkan. |
| Frasa cepat (offline) | 12 frasa umum yang sudah diterjemahkan, tanpa perlu internet. |
| Riwayat | Hanya menyimpan 3 putaran percakapan terakhir (6 kalimat). |
| Indikator sinyal (warna latar) | **Hijau** = siap/lancar · **Merah** = offline, sinyal lambat/putus, mic tidak merespons, atau terjemahan tersendat · **Putih** = hasil terjemahan sudah tampil. |

## Logika indikator sinyal

- Ping ringan ke halaman sendiri tiap 8 detik (timeout 5 detik); latensi > 2.500 ms dianggap lambat.
- Mic ditekan tetapi tidak aktif dalam 4 detik → merah ("mic tidak merespons").
- Mic aktif tetapi tidak ada teks masuk dalam 6 detik → merah ("suara tidak masuk").
- Terjemahan belum kembali dalam 12 detik → merah ("terjemahan tersendat").
- Terjemahan tampil → putih; kembali hijau saat mulai mengetik/merekam lagi.

## Ketergantungan (penting)

Aplikasi memakai kapabilitas runtime artefak claude.ai melalui `window.claude.use(...)`:

- `dictation` — pengenalan suara (voice note Claude)
- `sample` — mesin terjemahan (Claude)
- `tts` — suara pembacaan (fallback ke `speechSynthesis` bawaan HP)

Karena itu, **fitur mic dan terjemahan hanya berfungsi bila dibuka sebagai artefak di claude.ai** (akun pemilik / organisasi yang sama). Jika file ini dibuka langsung dari GitHub Pages atau penyimpanan lokal, yang tetap berjalan hanya frasa cepat, layar besar, dan pembacaan suara bawaan HP.

Untuk menjalankan di luar claude.ai, ganti fungsi `translate()` dan blok `claude.use('dictation')` dengan API lain (misalnya Web Speech API + layanan terjemahan dengan API key sendiri).

## Struktur

```
index.html   aplikasi lengkap (HTML + CSS + JS, tanpa dependensi selain Google Fonts "Hind")
README.md    dokumen ini
```
