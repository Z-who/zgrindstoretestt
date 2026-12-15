# ZGRINDSTORE

Situs statis berbahasa Indonesia untuk layanan grinding dan farming Roblox oleh pilot manusia anonim. Data layanan, kabar, permintaan, dan status demo tersimpan di localStorage browser.

## Struktur proyek

```text
zgrindstore/
├── index.html
├── admin.html
├── css/
│   ├── style.css
│   └── admin.css
├── js/
│   ├── site.js
│   └── admin.js
├── vercel.json
├── netlify.toml
├── .nojekyll
└── README.md
```

## Menjalankan secara lokal

Buka `index.html` langsung di browser atau jalankan server statis sederhana:

```sh
python -m http.server 8000
```

Lalu buka `http://localhost:8000`. Halaman admin demo berada di `/admin.html`. Gunakan email yang valid dan kata sandi apa saja.

Login admin hanya demonstrasi antarmuka, bukan autentikasi yang aman untuk produksi. Perubahan tersimpan di browser saat ini dan akan hilang jika penyimpanan browser dibersihkan. Tidak perlu database atau proses build.

## Fitur dan batas demo

- Katalog mencakup Blox Fruits, King Legacy, Grand Piece Online, Fisch, Bee Swarm Simulator, dan Pet Simulator 99.
- Paket layanan menampilkan contoh harga IDR dan estimasi sesi dua jam. Sesuaikan harga dan cakupan sebelum digunakan.
- Pilot tetap anonim. Situs tidak menampilkan nama, foto, atau profil pekerja.
- Form permintaan menyimpan nama pemain, kontak, game, paket, ID, status, dan waktu ke localStorage browser ini. Gunakan data fiktif saat mencoba dan hapus data dari dashboard demo bila sudah selesai. Tidak ada data yang dikirim ke server.
- Pelacakan pesanan dan perubahan status admin hanya berfungsi pada browser dan perangkat yang sama. Sistem pesanan nyata memerlukan backend yang aman.
- Form tidak meminta kata sandi Roblox. Jangan meminta pelanggan mengirim kata sandi lewat formulir atau chat.
- Alamat `hello@zgrindstore.example` adalah alamat contoh yang tidak dapat menerima email. Ganti dengan alamat bisnis yang benar sebelum publikasi.
- Testimoni di halaman depan adalah konten demo, bukan ulasan terverifikasi.

Deskripsi game merangkum halaman Roblox publik untuk [Blox Fruits](https://www.roblox.com/games/2753915549/Blox-Fruits), [King Legacy](https://www.roblox.com/games/4520749081/King-Legacy), [Fisch](https://www.roblox.com/games/9050835756/Fisch), [Bee Swarm Simulator](https://www.roblox.com/games/1537690962/Bee-Swarm-Simulator), dan [Pet Simulator 99](https://www.roblox.com/games/16041694176/Pet-Simulator-99). Periksa kembali informasi game sebelum publikasi.

## Deployment

### Vercel

1. Impor folder proyek atau repositorinya di Vercel.
2. Pilih preset **Other** bila diminta.
3. Kosongkan build command dan gunakan output directory `.`.
4. Deploy. `vercel.json` mengaktifkan clean URLs.

### Netlify

1. Impor repository melalui **Add new site → Import an existing project**, atau seret folder proyek ke Netlify Drop.
2. Kosongkan build command dan gunakan publish directory `.`.
3. Deploy. Header keamanan dasar tersedia di `netlify.toml`.

### GitHub Pages

1. Buat repository dan letakkan isi proyek di direktori root.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch (biasanya `main`) dan folder `/ (root)`, lalu pilih **Save**.
5. Tunggu deployment selesai. File `.nojekyll` menonaktifkan pemrosesan Jekyll dan path relatif mendukung project pages.

## Sebelum menerima pesanan nyata

Tetapkan harga, cakupan layanan, kebijakan pembatalan/refund, dan alamat kontak yang valid. Hubungkan formulir ke backend aman agar pesanan bisa diterima dan dilacak lintas perangkat. Situs ini adalah demo independen dan tidak berafiliasi dengan Roblox atau game yang disebutkan.

## Interaksi tambahan

- Cari game berdasarkan nama atau deskripsi dan filter daftar untuk menampilkan favorit.
- Simpan game favorit di localStorage browser.
- Tombol profil pemain demo mengisi formulir dengan data fiktif `DemoPlayer_ID`, Fisch, dan `demo@example.com`. Data formulir disimpan hanya di localStorage browser ini dan dapat dihapus dari dashboard demo. Gunakan data fiktif saat mencoba.
- FAQ dapat dibuka dan ditutup. Isinya menjelaskan cara kerja demo, privasi formulir, dan harga contoh.


Fitur interaktif tambahan mencakup pencarian game, favorit, rekomendasi paket, animasi scroll dan status, FAQ accordion, serta demo buyer profile. Tidak ada backend; seluruh data demo lokal bisa dilihat dan dihapus melalui admin demo di browser yang sama.



