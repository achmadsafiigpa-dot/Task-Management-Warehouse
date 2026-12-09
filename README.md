# Task Management Central Warehouse

Aplikasi satu file (`public/index.html`), siap di-host di Firebase Hosting dan disimpan di GitHub.

## Isi paket
```
public/index.html                          aplikasi (Dashboard, Task, Board, Plan, Jobdesc, Tim, Notifikasi)
firebase.json                              konfigurasi Firebase Hosting
.firebaserc                                ID project Firebase (WAJIB diganti)
.github/workflows/firebase-hosting-merge.yml   deploy otomatis dari GitHub (opsional)
.gitignore
```

## 1. Upload ke GitHub
```bash
cd cwh-task-management
git init
git add .
git commit -m "Task Management Central Warehouse"
git branch -M main
git remote add origin https://github.com/<akun>/<repo>.git
git push -u origin main
```

## 2. Deploy ke Firebase Hosting
1. Buat project di https://console.firebase.google.com (Hosting tidak butuh Authentication/Firestore).
2. Ganti `GANTI-DENGAN-PROJECT-ID-FIREBASE-ANDA` di `.firebaserc` (dan di file workflow) dengan Project ID Anda.
3. Di komputer: `npm i -g firebase-tools` → `firebase login` → `firebase deploy --only hosting`.
4. Alamat aplikasi: `https://<project-id>.web.app`

### Deploy otomatis dari GitHub (opsional)
Jalankan `firebase init hosting:github` di folder ini; perintah itu membuat secret
`FIREBASE_SERVICE_ACCOUNT` di repo GitHub Anda. Setelah itu, setiap push ke `main` otomatis ter-deploy.

## PENTING — batasan versi saat ini
`index.html` ini masih berjalan dalam **mode demo**:
- Data (task, user, notifikasi) disimpan di **localStorage browser** masing-masing perangkat — **tidak dibagikan antar pengguna**.
- Login hanya memilih nama dari daftar, **tanpa password**; siapa pun bisa memilih akun Admin.
- `FIREBASE_CONFIG` di file tersebut belum dipakai oleh kode (belum ada sinkronisasi Firestore/Authentication).
- `EMAIL_CONFIG.webhookUrl` kosong, jadi email notifikasi belum terkirim.

Artinya, setelah dideploy, tiap korlap/mandor akan melihat data demo di browsernya sendiri, bukan data bersama.
Untuk pemakaian nyata dengan akses per korlap/mandor, langkah berikutnya adalah menyambungkan aplikasi ke
Firebase Authentication + Firestore (beserta `firestore.rules` yang membatasi akses per PIC).

## Perubahan terbaru
- **Rekap Task** (menu "Rekap Task") dan **Detail Task** (menu "Detail Task"): klik baris di rekap untuk membuka rincian tahapan task tersebut.
- Menu samping tidak lagi menampilkan "Area Operasional" (filter Area tetap ada di Rekap Task).
- **Approval**: admin dapat menyetujui/menolak per task atau banyak sekaligus (centang baris). Status tersimpan beserta nama dan waktu.
- **Cetak**: Rekap Task dan Detail Task (A4 landscape, kolom tanda tangan). Jika ada baris dicentang, hanya itu yang dicetak.
- **Unduh Excel**: Rekap Task dan Detail Task.
- **Reminder WhatsApp**: menu "Reminder WA" mengirim daftar pekerjaan outstanding ke nomor WA tiap PIC. Isi nomor WA di menu *Tim & Jabatan*.
  - Tanpa webhook: tombol "Buka WhatsApp" membuka chat dengan pesan siap kirim (kirim manual).
  - Dengan webhook (Apps Script / Cloud Function / gateway WA): tombol "Kirim ke Semua PIC" mem-POST `{type, to, name, count, message}`.
  - Opsi "kirim otomatis 1x/hari" berjalan saat admin membuka aplikasi. Untuk pengiriman terjadwal tanpa membuka aplikasi, perlu Cloud Function terjadwal.
