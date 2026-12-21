# Project Scheduler

Satu file `index.html`, tanpa build. Data awal tersimpan di browser (draf lokal); cloud memakai Firebase Auth (Google) + Firestore.

## Publish ke GitHub Pages
1. Taruh `index.html` di repo, aktifkan Settings > Pages (branch main, folder root).
2. Buka `https://<username>.github.io/<repo>/`.

## Hubungkan Firestore
1. Firebase Console: buat project, tambah Web app, salin `firebaseConfig`.
2. Tempel ke konstanta `FIREBASE_CONFIG` di bagian atas script `05` (cari teks `ISI_API_KEY` di index.html).
3. Build > Firestore Database: buat database. Tab Rules: tempel isi `firestore.rules`, Publish.
4. Build > Authentication: aktifkan provider Google. Settings > Authorized domains: tambahkan `<username>.github.io`.
5. Jadikan diri sendiri editor: di Firestore buat koleksi `editors`, dokumen dengan Document ID = email Google Anda (huruf kecil), isi field bebas (misal `ok: true`). Tambah editor lain dengan cara sama.

## Cara pakai singkat
- Orang lain membuka link `...?s=<id>` (tombol Bagikan): hanya lihat. Editor harus Masuk dengan Google.
- Dua penyimpanan: dokumen `scenarios/{id}` (metadata) dan `scenarioData/{id}` (isi JSON). Batas ~1 MB per skenario.
- Dependensi: FS/SS/FF/SF dengan lag. Tanggal mulai aktivitas yang punya dependensi mengikuti predecessor, kecuali dikunci.
- Di layar sentuh, drag-drop tidak tersedia: pakai menu baris (⋯) > Pindahkan ke / naik / turun / indent.
- Catatan: config Firebase web memang publik; keamanan ada di Firestore rules, bukan di config.
