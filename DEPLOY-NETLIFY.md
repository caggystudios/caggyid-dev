# Panduan Deploy: Netlify (Frontend) + Render (Backend)

Netlify **tidak bisa** menjalankan server Node.js yang hidup terus-menerus (dia hanya untuk file
statis & fungsi serverless singkat). Karena backend kita perlu jalan terus & simpan data,
kita pisah jadi dua bagian:

- **Netlify** → menyajikan folder `public/` (website + admin panel)
- **Render.com** → menjalankan `server.js` (API + penyimpanan data)

Kode di project ini **sudah disiapkan** untuk mode ini (CORS, cookie lintas domain, URL gambar
otomatis). Kamu tinggal ikuti langkah di bawah.

---

## BAGIAN 1 — Deploy Backend ke Render

### 1.1 Push kode ke GitHub
1. Buat repository baru di [github.com](https://github.com) (bisa privat), misal `caggyid-dev`.
2. Upload seluruh isi folder project ini ke repo tersebut (lewat GitHub Desktop, web upload, atau `git push`).

### 1.2 Buat Web Service di Render
1. Daftar/login di [render.com](https://render.com) (bisa pakai akun GitHub).
2. Klik **New +** → **Web Service**.
3. Pilih repo GitHub `caggyid-dev` yang tadi kamu buat.
4. Isi konfigurasi:
   - **Name**: `caggyid-dev` (bebas, ini akan jadi bagian dari URL)
   - **Region**: pilih yang terdekat (Singapore kalau ada)
   - **Branch**: `main`
   - **Runtime**: Node
   - **Build Command**: (kosongkan saja, tidak ada dependency untuk di-install)
   - **Start Command**: `node server.js`
   - **Instance Type**: Free
5. Klik **Advanced** → tambahkan **Environment Variables**:
   | Key | Value |
   |---|---|
   | `ALLOWED_ORIGIN` | `https://NAMA-SITUS-KAMU.netlify.app` (isi setelah tahu URL Netlify di Bagian 2 — sementara isi apa saja dulu, nanti diedit ulang) |
   | `PUBLIC_BASE_URL` | `https://caggyid-dev.onrender.com` (samakan dengan nama service yang kamu pilih) |
6. Klik **Create Web Service**. Tunggu proses deploy selesai (biasanya 1-2 menit).
7. Setelah selesai, catat URL backend kamu, contoh: `https://caggyid-dev.onrender.com`

> ⚠️ **Catatan Render Free Tier**: layanan gratis akan "tidur" setelah 15 menit tanpa aktivitas,
> dan bangun lagi otomatis saat ada request (butuh ~30 detik pertama kali). Selain itu, data yang
> tersimpan di `data/*.json` bisa ikut ter-reset saat Render melakukan redeploy otomatis dari commit
> baru. Untuk blog/proyek yang sifatnya permanen, sebaiknya nanti upgrade ke plan berbayar dengan
> **Persistent Disk**, atau migrasi penyimpanan ke database sungguhan — bisa saya bantu kalau sudah
> siap ke tahap itu.

---

## BAGIAN 2 — Deploy Frontend ke Netlify

Frontend yang di-deploy hanya folder **`public/`** (bukan seluruh project).

### Opsi A — Drag & drop (paling cepat, tanpa GitHub)
1. Buka [app.netlify.com/drop](https://app.netlify.com/drop).
2. Login/daftar Netlify.
3. Seret (drag) folder `public` dari komputer kamu ke halaman tersebut.
4. Netlify otomatis deploy dan kasih URL, contoh: `https://random-name-123.netlify.app`.
5. (Opsional) Ganti nama situs: **Site settings** → **Change site name** → isi `caggyid-dev` → URL jadi `https://caggyid-dev.netlify.app`.

### Opsi B — Lewat GitHub (lebih rapi, auto-deploy tiap ada perubahan)
1. Login ke [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project**.
2. Pilih GitHub, lalu pilih repo `caggyid-dev` yang sama dari Bagian 1.
3. Isi konfigurasi build:
   - **Base directory**: (kosongkan)
   - **Build command**: (kosongkan, tidak ada proses build)
   - **Publish directory**: `public`
4. Klik **Deploy site**.

Catat URL Netlify kamu, misal `https://caggyid-dev.netlify.app`.

---

## BAGIAN 3 — Sambungkan Frontend ↔ Backend

### 3.1 Update `ALLOWED_ORIGIN` di Render
1. Kembali ke dashboard Render → service `caggyid-dev` → tab **Environment**.
2. Set `ALLOWED_ORIGIN` = URL Netlify kamu persis, contoh: `https://caggyid-dev.netlify.app`
   (tanpa tanda `/` di akhir).
3. Simpan → Render otomatis restart service.

### 3.2 Update `API_BASE` di frontend
1. Buka file `public/js/config.js` di komputer kamu (atau langsung edit di GitHub).
2. Ubah baris terakhir jadi:
   ```js
   const API_BASE = 'https://caggyid-dev.onrender.com';
   ```
   (ganti dengan URL backend Render kamu, tanpa `/` di akhir)
3. Simpan, lalu deploy ulang ke Netlify:
   - **Opsi A**: seret ulang folder `public` ke [app.netlify.com/drop](https://app.netlify.com/drop)
   - **Opsi B**: commit & push perubahan ke GitHub, Netlify auto-deploy

### 3.3 Selesai — Tes
1. Buka situs Netlify kamu, pastikan blog/proyek/nama muncul (artinya berhasil ambil data dari Render).
2. Buka `https://NAMA-SITUS.netlify.app/admin/login.html`, login dengan `admin` / `CaggyID#2026`.
3. Coba tambah blog/proyek — kalau berhasil tersimpan dan muncul di halaman utama, semua sudah tersambung dengan benar.
4. **Segera ganti password admin** lewat tab Keamanan.

---

## Ringkasan Arsitektur

```
Pengunjung
   │
   ▼
Netlify (https://caggyid-dev.netlify.app)   ← file statis: HTML, CSS, JS, admin panel
   │  fetch API (CORS + cookie SameSite=None)
   ▼
Render (https://caggyid-dev.onrender.com)   ← server.js: API, autentikasi, data JSON, upload gambar
```

## Troubleshooting

| Masalah | Kemungkinan penyebab |
|---|---|
| Blog/proyek tidak muncul di Netlify | `API_BASE` di `config.js` belum diisi/salah, atau backend Render belum menyala |
| Login admin gagal terus / "CSRF token tidak valid" | `ALLOWED_ORIGIN` di Render tidak persis sama dengan URL Netlify (perhatikan `https://`, tanpa `/` di akhir) |
| Gambar blog/proyek tidak tampil | `PUBLIC_BASE_URL` di Render belum diisi dengan URL Render yang benar |
| Loading pertama lambat | Wajar di Render Free Tier — server "tidur" setelah 15 menit tanpa aktivitas |
| Data blog/proyek hilang setelah beberapa waktu | Render Free Tier bisa reset filesystem saat redeploy — upgrade ke Persistent Disk atau migrasi ke database untuk produksi jangka panjang |
