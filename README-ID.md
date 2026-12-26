# PR.SOCIAL Worker Manager — PWA

Versi awal ini adalah **dashboard pemantauan read-only**. Tidak ada endpoint untuk mengambil assignment (`/getOrders`), melakukan tindakan Instagram, atau melaporkan tugas (`/report`).

## Yang ditampilkan
- Kesehatan API (`/health`)
- Layanan aktif dan jumlah order terbuka (`/services`)
- Akun Instagram tertaut dan jumlah tugas selesai (`/accounts`)
- Catatan penghasilan manual lokal di browser

## Penting tentang penghasilan
Dokumentasi Public API v1 yang diperiksa tidak mencantumkan endpoint untuk membaca saldo atau riwayat transaksi. Karena itu, dashboard tidak mengklaim angka pendapatan sebagai saldo resmi. Catatan manual hanya tersimpan pada sesi/perangkat browser dan dapat hilang jika data situs dihapus.

## Deploy ke Netlify
1. Ekstrak ZIP ini.
2. Unggah isi folder ke repository GitHub atau deploy folder ini ke Netlify.
3. Di Netlify: **Site configuration → Environment variables**, tambahkan:
   - Key: `PRSOCIAL_API_TOKEN`
   - Value: API key PR.SOCIAL Anda (`prsa_...`)
4. Jangan memasukkan API key ke `index.html`, `app.js`, atau chat.
5. Trigger deploy ulang setelah environment variable disimpan.
6. Buka URL situs Netlify. Dashboard akan mencoba membaca API.

## PWA Android
Buka situs melalui Chrome Android → menu ⋮ → **Tambahkan ke layar utama** atau **Install app**.

## Catatan
- Token hanya digunakan di Netlify Function, bukan browser.
- Endpoint yang diizinkan oleh proxy hanya `health`, `services`, dan `accounts`.
- Fungsi ini belum memiliki login admin tambahan. Jangan bagikan URL dashboard bila Anda tidak ingin orang lain melihat data layanan/akun.
- Untuk statistik penghasilan akurat, periksa saldo/riwayat di akun PR.SOCIAL; sinkronisasi saldo belum tersedia pada endpoint yang terdokumentasi.
