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

## Struktur (disamakan dengan Workshop GPA: Task = Work Order)
- **Dashboard Task**: kartu gradien, tren per bulan, status, per area, jatuh tempo terdekat, beban per PIC.
- **Master Log Task** (= Master Log WO): No. Task, Tanggal, Pekerjaan, Area, Prioritas, PIC, Progres, Dokumen. Tombol per baris: Update, Form, Ubah, Hapus. Klik nomor task untuk membuka Rekap Pekerjaan.
  - Dokumen mengikuti alur GPA: Draft → Release (wajib sudah ada pekerjaan, lalu muncul notifikasi WhatsApp/webhook) → Setujui/Tolak (admin) → Buka lagi.
- **Rekap Pekerjaan**: "Lembar isi pekerjaan" dengan kolom Pekerjaan, Uraian aktivitas, PIC, Pelaksana, Jam, Status, Target selesai (bisa paste dari Excel). Tabel rekap memuat Jadwal, Selesai oleh, Tgl selesai, Hasil/catatan. Status bisa diubah langsung.
- **Update progres** (dari Master Log): ubah status, selesai oleh, tanggal, hasil per pekerjaan, plus "Tandai semua selesai".
- **Form Task List** (= Form Work Order): lembar cetak (setengah kertas 3-ply, continuous, A4), 4 kolom tanda tangan, cetak langsung, unduh file, unduh Excel.
- Status bar: Area, jumlah anggota, Last Update, System Online/Offline.
- **Reminder WA**: daftar pekerjaan outstanding dikirim ke WA tiap PIC (nomor diisi di Tim & Jabatan); nomor tujuan notifikasi rilis diatur di halaman yang sama.
