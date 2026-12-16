# SIPENA versi 1.0 — prototipe PWA

## Fitur prototipe
- Profil guru/sekolah dan semester.
- Data siswa kelas 1–6.
- TP dengan kode, deskripsi, indikator, KKTP, dan tipe instrumen.
- Pertemuan per TP.
- Input penilaian langsung per siswa dan indikator.
- Rubrik BB/MB/BSH/SB atau angka 0–100.
- Rekap ketuntasan dan catatan perkembangan.
- Jurnal yang diisi otomatis dari TP/pertemuan dan saran tindak lanjut berdasarkan nilai.
- Impor siswa CSV/XLSX, ekspor siswa/nilai CSV, pencadangan JSON.
- Tampilan responsif dan PWA untuk dipasang di Android.

## Cara menjalankan
1. Ekstrak ZIP.
2. Untuk uji cepat, buka `index.html` di browser. Beberapa fitur PWA membutuhkan hosting HTTPS.
3. Untuk memasang di Android: unggah folder ini ke hosting HTTPS, buka alamatnya dengan Chrome Android, lalu pilih **Tambahkan ke layar utama** / **Install app**.

## Penting: penyimpanan online lintas perangkat
Versi prototipe ini saat ini menyimpan data di `localStorage` browser/perangkat. Artinya data tidak otomatis tersinkron ke perangkat lain. Agar sesuai kebutuhan online:
1. Buat proyek Firebase di https://console.firebase.google.com/
2. Aktifkan Authentication (Email/Password) dan Cloud Firestore.
3. Tambahkan konfigurasi Firebase ke aplikasi dan implementasikan aturan keamanan berbasis UID pengguna/sekolah.
4. Uji akun, pemisahan data antarguru, pencadangan, dan pemulihan sebelum memasukkan data siswa sungguhan.

Jangan menganggap data lokal sebagai cadangan online. Jangan memasukkan NISN atau data pribadi sensitif ke hosting publik tanpa autentikasi dan aturan akses yang benar.

## Format impor daftar siswa
Kolom header yang dikenali: `kelas`, `nama`, `absen`, `nisn`.
Contoh:
kelas,nama,absen,nisn
Kelas 4,Andi,1,0001234567

## Catatan penilaian
- Untuk instrumen rubrik BB–MB–BSH–SB, prototipe memakai pemetaan skor bantu 25/50/75/100 untuk menghitung rata-rata. Ini hanya pemetaan awal dan harus disesuaikan dengan rubrik/KKTP resmi yang digunakan guru.
- Ketuntasan dihitung dari rata-rata indikator pada satu pertemuan dibandingkan KKTP TP. Sekolah/guru dapat menetapkan metode agregasi berbeda; sesuaikan sebelum digunakan sebagai laporan resmi.
- Jurnal otomatis adalah draf yang wajib diperiksa dan disahkan guru.
- Unggah nilai massal Excel belum diaktifkan; impor siswa sudah tersedia. Input nilai dapat dilakukan langsung. Struktur ekspor nilai disediakan untuk kebutuhan integrasi berikutnya.

## Rencana tahap berikutnya
- Integrasi Firebase Authentication + Firestore.
- Impor Excel nilai dengan pemetaan kolom.
- Rubrik indikator dengan deskriptor khusus tiap tingkat.
- Rekap perkembangan lintas pertemuan/semester dan PDF rapor perkembangan.
- Mode offline-first dengan antrean sinkronisasi.
