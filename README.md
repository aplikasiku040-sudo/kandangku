# BroilerFin: tampilan di Vercel, data di Google Sheets

## 1. Apps Script (spreadsheet yang lama)
1. Di sheet **Pengaturan**, ganti `pinAdmin` menjadi minimal 6 karakter (jangan diawali 0).
2. Ganti seluruh isi `Code.gs` dengan file `Code.gs` yang baru.
3. **Deploy > Manage deployments > Edit (pensil) > Version: New version > Deploy**.
   Jangan pilih "New deployment", karena URL-nya akan berubah.
4. File `index` di Apps Script boleh dihapus.

## 2. GitHub dan Vercel
1. Upload `index.html` ke repository GitHub (ganti file wrapper iframe jika namanya `index.html`).
2. Di Vercel: Add New > Project > pilih repo > Framework **Other** > Deploy.

## Perubahan selanjutnya
- Tampilan atau fitur di layar: edit `index.html` di GitHub, Commit, otomatis deploy.
- Cara menyimpan data atau kolom sheet: tetap edit `Code.gs`, lalu deploy **New version**.

Jika URL Web App berubah, ganti `API_URL` di `index.html`.
