# E-Tiket Event: Pendaftaran Online + Tiket QR + Check-in Panitia

Aplikasi web gratis berbasis **Google Apps Script + Google Sheets** untuk acara seminar, workshop, kajian, lomba, reuni, atau acara komunitas.

- Peserta mendaftar dari HP dan langsung mendapat **e-tiket ber-QR** (bisa disimpan sebagai gambar dan dikirim ke email).
- Panitia memindai QR di pintu masuk memakai **kamera HP**. Tiket yang sudah dipakai otomatis ditolak.
- Admin melihat statistik pendaftar, kehadiran, grafik, dan bisa mengunduh data ke Excel.

Tanpa hosting, tanpa database server. Semua data tersimpan di Google Sheets milikmu.

Dibuat oleh **Papicode** · https://www.papicode.id

---

## Isi folder

| File | Fungsi |
|---|---|
| `Code.gs` | Logika server (pendaftaran, kuota, check-in, admin) |
| `Index.html` | Halaman pendaftaran + e-tiket |
| `Scan.html` | Pemindai check-in untuk panitia |
| `Admin.html` | Dashboard admin |
| `Css.html` | Gaya tampilan bersama |
| `appsscript.json` | Pengaturan zona waktu & izin |

## Cara pasang (±10 menit)

1. Buka https://sheets.new untuk membuat Google Spreadsheet baru. Beri nama, misalnya `E-Tiket Workshop`.
2. Klik menu **Ekstensi → Apps Script**.
3. Di editor Apps Script:
   - Hapus isi `Code.gs`, lalu tempel isi file `Code.gs` dari folder ini.
   - Klik **+** di samping *Files* → **HTML**, buat file `Index`, `Scan`, `Admin`, dan `Css` (tanpa `.html`), lalu tempel isinya masing-masing.
   - Klik ikon roda gigi **Project Settings**, centang **Show "appsscript.json" manifest file in editor**, lalu ganti isi `appsscript.json` dengan file dari folder ini.
4. Pilih fungsi **setup** di dropdown atas, lalu klik **Run**. Saat diminta izin: **Review permissions → pilih akun → Advanced → Go to ... (unsafe) → Allow**. Ini normal untuk script buatan sendiri.
5. Kembali ke spreadsheet, isi sheet:
   - **Pengaturan**: nama acara, tanggal (`yyyy-mm-dd`), jam, tempat, alamat, link Google Maps, batas pendaftaran, dan warna aksen. **Wajib ganti `password_admin` dan `pin_panitia`.**
   - **Tiket**: jenis tiket beserta kuotanya (misalnya Reguler 150, VIP 30). Isi kolom *Aktif* dengan `TIDAK` untuk menyembunyikan jenis tiket.
6. Klik **Deploy → New deployment → ikon roda gigi → Web app**:
   - *Execute as*: **Me**
   - *Who has access*: **Anyone**
   Klik **Deploy**, lalu salin **Web app URL**.
7. Bagikan URL tersebut ke calon peserta. Halaman lain:
   - Pemindai panitia: tambahkan `?page=scan` di akhir URL
   - Dashboard admin: tambahkan `?page=admin` di akhir URL

> Setiap kali mengubah kode: **Deploy → Manage deployments → ikon pensil → Version: New version → Deploy**, agar perubahan tayang di URL yang sama.

## Mencoba dengan data contoh

Jalankan fungsi **buatDataContoh** (di spreadsheet percobaan, bukan yang dipakai sungguhan) untuk mengisi 160 peserta contoh. Sebagian sudah check-in, jadi dashboard langsung terisi.

## Tips hari H

- Siapkan 1 HP per pintu masuk. Isi nama pos (misalnya *Gerbang A*) saat masuk pemindai agar tercatat siapa yang memindai.
- Peserta yang lupa membawa HP bisa dicari lewat tombol **Cari nama peserta** di pemindai.
- Salah pindai? Admin bisa membatalkan check-in dari dashboard.
- Kuota email gratis Google sekitar 100 email per hari. Untuk acara yang sangat besar, set `kirim_email` ke `TIDAK`. Peserta tetap mendapat e-tiket di layar dan bisa membukanya lagi lewat **Lihat tiketku**.

## Keamanan yang sudah ada

- Kuota dan check-in memakai **LockService**: dua pendaftar terakhir tidak bisa sama-sama lolos melebihi kuota, dan satu tiket tidak bisa check-in dua kali.
- Sesi panitia dan admin memakai token bertanda tangan **HMAC**. Mengganti PIN atau password di sheet langsung membatalkan sesi lama.
- Percobaan PIN/password dan pencarian tiket dibatasi (dikunci 15 menit setelah terlalu banyak salah).
- Halaman e-tiket tidak menampilkan nomor WhatsApp, dan email disamarkan.
- Ekspor CSV aman dari *formula injection* di Excel.
- Ada jebakan bot (*honeypot*) di form pendaftaran.

## Lisensi

Gratis untuk dipakai, dipelajari, dan dimodifikasi, termasuk untuk acara berbayar milikmu. Tidak boleh dijual ulang sebagai source code tanpa perubahan berarti.
