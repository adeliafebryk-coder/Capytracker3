# Capytracker 🦫 (dulu Dompet)

Pencatat keuangan pribadi berbahasa Indonesia yang jalan sepenuhnya di browser. Tidak ada akun, tidak ada server, tidak ada iklan. Satu file `index.html`, bisa dipasang di layar utama HP sebagai PWA.

## Fitur

- **Tampilan krem + hijau sage** dengan navigasi 5 tab (Beranda, Transaksi, Rekening, Insight, Lainnya), kartu Total Saldo yang bisa disembunyikan, aksi cepat, dan ringkasan bulan ini dengan cincin budget. Daftar transaksi dikelompokkan per hari dan bisa difilter Semua/Pemasukan/Pengeluaran
- Catat pemasukan, pengeluaran, transfer antar rekening, dan setoran ke tujuan tabungan
- Tagihan bulanan dan cicilan, lengkap dengan kalender jatuh tempo (logo tiap tagihan, tanda ✓ untuk yang sudah lunas)
- **Piutang**: catat uang yang dipinjam teman atau belanjaan yang kamu talangi. Pelunasan (tunai atau rekening) tidak dihitung sebagai pemasukan, dan uang yang kamu talangi tidak dihitung sebagai pengeluaran harian
- Atur tanggal gajian, budget bulanan, jatah harian, dan jadwal nabung
- **Dua gajian sebulan**: tiap gajian punya nama (mis. Gaji utama dan Gaji service), tanggal, dan nominal sendiri. Kalender menandai tanggalnya dengan 💰, dan ada tombol "Catat gaji masuk" supaya pemasukan tercatat sekali tap. Budget bulanan dibagi per hari (jatah harian tetap sama di kedua siklus), sedangkan target tabungan dibagi sesuai besar tiap gaji
- Kalkulator nabung dan dana tak terduga
- **Level keuangan** (skor 0–100) dari rasio pengeluaran, ketahanan saldo, kepatuhan budget, tagihan, dan tabungan
- **Gaya Capy**: maskot Capy ngasih nasihat sesuai kondisi jatah harian dan tagihan, dengan 5 karakter (Kalem, Coach Tegas, Gen-Z, Eyang, Drama) yang bisa dipilih atau diacak di Profil
- Pengingat harian, scan struk (OCR), undo, banyak profil dengan PIN
- Ekspor/impor JSON (backup) dan ekspor CSV

## Menjalankan

**Cara cepat:** buka `index.html` di browser. Fitur PWA (pasang di layar utama, offline, notifikasi) butuh dilayani lewat HTTPS atau `localhost`.

**GitHub Pages:**
1. Upload semua file di repo ini ke branch `main`.
2. Buka *Settings → Pages*, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Buka alamat `https://<username>.github.io/<nama-repo>/` di HP, lalu *Bagikan → Tambah ke Layar Utama* (iPhone) atau *Pasang aplikasi* (Android).

**Lokal:** `python3 -m http.server 8000` lalu buka `http://localhost:8000`.

## Data dan privasi

- Semua data disimpan di `localStorage` browser perangkatmu. Tidak ada yang dikirim ke server.
- Data di Safari dan data di app layar utama iPhone **terpisah**. Pasang dulu ke layar utama sebelum mulai mencatat, atau pindahkan lewat Ekspor → Impor.
- Safari biasa bisa menghapus data situs yang lama tidak dibuka. Ekspor JSON secara berkala.
- Ganti perangkat berarti ekspor di perangkat lama, impor di perangkat baru. **Impor hanya dari backup milikmu sendiri.**
- Dua hal dimuat dari internet: font dari Google Fonts, dan pustaka OCR Tesseract.js (jsDelivr) saat pertama kali memakai scan struk. Tanpa internet, tampilan memakai font cadangan dan scan struk tidak jalan.

## Batasan keamanan (baca ini)

- **PIN hanya mengunci tampilan, bukan enkripsi.** Data tetap tersimpan apa adanya di browser. Siapa pun yang bisa membuka browser/profil perangkatmu bisa membacanya.
- PIN 4–6 angka mudah ditebak jika datanya diambil. Jangan anggap PIN sebagai perlindungan kuat.
- Jangan pernah meng-commit file backup (`dompet-backup.json`) atau CSV ke repo publik. `.gitignore` sudah mengabaikannya.

## Menyesuaikan Level keuangan

Level keuangan menganggap seseorang butuh minimal sejumlah uang per hari. Nilai awalnya **Rp50.000/hari**. Ubah lewat *Semua menu → Rencana → 🍚 Min. harian*. Isi `0` untuk mematikan batas ini, kosongkan untuk kembali ke Rp50.000. Angka ini perkiraan umum, bukan standar resmi; sesuaikan dengan gaya hidupmu.

## Struktur

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (HTML, CSS, JS) |
| `sw.js` | Service worker (cache offline, klik notifikasi) |
| `manifest.webmanifest` | Metadata PWA |
| `icon-*.png` | Ikon (180, 192, 512 px) |

## Rilis baru

Naikkan `APP_BUILD` di `index.html` dan `CACHE` di `sw.js` ke nilai yang sama. Itu yang membuat pengguna lama otomatis membuang cache versi sebelumnya.

## Lisensi

Belum dipilih. Tanpa lisensi, orang lain secara hukum tidak boleh memakai atau memodifikasi kode ini. Tambahkan lewat GitHub: *Add file → Create new file → ketik `LICENSE`* lalu pilih templat (misalnya MIT).
