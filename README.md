# ZatiFize Store - panduan online

Isi folder ini:

- `index.html`  aplikasi (satu file, semua fitur)
- `sw.js`  service worker (mode offline & pasang sebagai aplikasi)
- `database/supabase-setup.sql`  SQL pembuat tabel Supabase
- `database/firebase-rules.json`  contoh Rules Firebase Realtime Database
- `database/server-sendiri-zatifize-server.js`  server Node.js (opsional, untuk LAN atau VPS)

Hanya `index.html` dan `sw.js` yang diunggah ke GitHub. Folder `database/` tidak perlu diunggah.

---------------------------------------------------------------------
## BAGIAN 1. Publikasi di GitHub Pages
---------------------------------------------------------------------
1. Buka github.com, daftar atau login.
2. Tombol + (kanan atas) > New repository. Nama: `zatifize`. Pilih Public. Klik Create repository.
3. Klik "uploading an existing file". Pilih `index.html` dan `sw.js` dari folder ini. Klik Commit changes.
4. Buka Settings > Pages. Source: "Deploy from a branch". Branch: `main`, folder: `/ (root)`. Klik Save.
5. Tunggu 1-2 menit lalu muat ulang halaman Pages. Alamat muncul: `https://USERNAME.github.io/zatifize/`
6. Buka alamat itu di HP/PC. Selesaikan pendaftaran toko (atau pilih demo untuk mencoba).
7. Pasang di layar utama: Chrome Android > menu ⋮ > "Instal aplikasi" / "Tambahkan ke layar utama".

Memperbarui versi: unggah ulang `index.html` dan `sw.js` ke repository (Add file > Upload files, timpa).
Naikkan angka di `sw.js` baris `const C='zatifize-v1'` menjadi `zatifize-v2`, dst., agar HP lain memuat versi baru.

PENTING: tanpa database online, data tiap perangkat tersimpan di browser perangkat itu sendiri
dan tidak otomatis sama di perangkat lain. Untuk berbagi data antar kasir/perangkat, lanjut ke Bagian 2.
Tetap buat backup rutin dari menu Database.

---------------------------------------------------------------------
## BAGIAN 2A. Database online dengan Supabase (disarankan)
---------------------------------------------------------------------
Gratis untuk pemakaian toko kecil.

1. Buka supabase.com > Sign in > New project. Isi nama, password database (simpan), region terdekat
   (Singapore). Tunggu project siap (sekitar 2 menit).
2. Menu kiri SQL Editor > New query. Salin seluruh isi `database/supabase-setup.sql` > Run.
   Harus muncul "Success". (Isi SQL yang sama juga ada di aplikasi, tombol salin di halaman Database.)
3. Menu Project Settings > Data API: salin **Project URL** (`https://xxxx.supabase.co`).
4. Menu Project Settings > API Keys: salin key **anon public**. Jangan memakai service_role.
5. Di aplikasi: menu **Database**, pilih mode Cloud, jenis **Supabase**.
   Isi URL project dan API key (anon public), lalu **Hubungkan**.
   - Perangkat PERTAMA (data sudah ada): setelah terhubung, data perangkat ini ikut tersinkron ke cloud.
     Jika muncul pilihan data mana yang dipakai, pilih data perangkat ini.
   - Perangkat LAIN: di layar awal pilih menghubungkan ke cloud (tombol "Hubungkan & ambil data"),
     atau di menu Database pilih "ambil data server". Data perangkat itu akan diganti data cloud.
6. Tekan "Uji koneksi". Pesan umum jika gagal:
   - "tabel zatifize_data belum dibuat" > ulangi langkah 2.
   - "API key ditolak" > key salah atau bukan anon public.
7. Untuk data tersimpan di cloud: ubah transaksi di satu perangkat, buka perangkat lain, lihat apakah muncul.

Keamanan: siapa pun yang memegang URL + anon key bisa membaca/menulis data. Jangan bagikan di tempat umum,
dan jangan simpan di repository GitHub. Beri key hanya ke perangkat kasir toko.

---------------------------------------------------------------------
## BAGIAN 2B. Database online dengan Firebase Realtime Database
---------------------------------------------------------------------
1. console.firebase.google.com > Add project > ikuti langkah (Analytics boleh dimatikan).
2. Build > Realtime Database > Create Database. Pilih lokasi (Singapore), mulai dalam **test mode**.
3. Tab Rules: tempel isi `database/firebase-rules.json`, klik Publish.
   (Rules ini terbuka untuk siapa pun yang tahu alamat database. Jaga kerahasiaan alamatnya.
   Test mode bawaan Firebase kedaluwarsa dalam 30 hari, jadi Rules ini wajib diganti.)
4. Tab Data: salin URL database (`https://xxxx-default-rtdb.<region>.firebasedatabase.app`).
5. Di aplikasi: menu **Database** > Cloud > **Firebase**. Isi URL database. Token boleh kosong. Hubungkan.
6. Alurnya sama seperti Supabase: perangkat pertama mengirim data, perangkat lain mengambil data.

---------------------------------------------------------------------
## BAGIAN 2C. Server sendiri (LAN toko / VPS)
---------------------------------------------------------------------
Untuk toko dengan 1 komputer/HP sebagai server dan kasir lain lewat WiFi.
1. Pasang Node.js (di Android: Termux > `pkg install nodejs`).
2. Taruh `index.html`, `sw.js`, dan `database/server-sendiri-zatifize-server.js` dalam satu folder yang sama.
3. Jalankan: `node server-sendiri-zatifize-server.js` (opsional token: `TOKEN=rahasia node server-sendiri-zatifize-server.js`).
4. Di perangkat kasir buka `http://IP-SERVER:8080` dan pilih mode Server LAN di menu Database.
5. Data tersimpan di `zatifize-state.json` (backup otomatis `zatifize-state.bak.json`).

---------------------------------------------------------------------
## Catatan
---------------------------------------------------------------------
- Supabase/Firebase tidak bisa diuji dari tempat saya membuat aplikasi ini. Langkah di atas belum dicoba
  dengan akun nyata. Coba dulu dengan data demo sebelum dipakai untuk toko sebenarnya.
- Selalu pakai HTTPS (GitHub Pages sudah otomatis) agar kamera scan dan pemasangan aplikasi bisa jalan.
