# Daftar Pemberi Snack Pengajian Malam Senin

Situs statis untuk menampilkan jadwal petugas pemberi snack pengajian,
periode 20 September 2026 – 10 Januari 2027.
**Masjid An-Nuur & Langgar Kakung, Kotagede.**

## Struktur folder

```
daftar-snack/
├── index.html
├── css/style.css
└── assets/logo.svg
```

## Cara menambah / mengubah jadwal

Buka `index.html`, cari baris `<tbody>...</tbody>`. Setiap baris jadwal
berbentuk:

```html
<tr>
  <td class="no">1</td>
  <td class="nama">Bp. Sagiman</td>
  <td class="tanggal">20 September 2026</td>
  <td><span class="badge masjid">Masjid An-Nuur</span></td>
</tr>
```

- Ganti angka, nama, dan tanggal sesuai kebutuhan.
- Untuk kolom "Tempat": gunakan `class="badge masjid"` untuk Masjid An-Nuur,
  atau `class="badge langgar"` untuk Langgar Kakung — warnanya otomatis
  menyesuaikan.
- Untuk menambah baris baru, salin (copy-paste) satu blok `<tr>...</tr>`
  lalu ubah isinya.

## Cara upload ke GitHub & tayangkan lewat GitHub Pages

1. Buat repository baru di GitHub (public).
2. Upload seluruh isi folder ini lewat "Add file → Upload files", atau lewat git:
   ```bash
   git init
   git add .
   git commit -m "Daftar pemberi snack pengajian"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
3. Tambahkan file kosong bernama `.nojekyll` di root repo (mencegah error build).
4. Buka **Settings → Pages**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Situs akan tayang di `https://USERNAME.github.io/NAMA-REPO/`.
