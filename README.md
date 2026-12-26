# 🎮 Portfolio Teacher Hanis: Pengembaraan Mengenali Diri Saya

Laman web e-portfolio interaktif 2D bergaya retro pixel untuk bakal guru.

## 📁 Struktur Folder Projek

Pastikan folder projek anda mempunyai susunan seperti berikut sebelum dimuat naik ke GitHub:

```text
portfolio-teacher-hanis/
├── index.html       # Fail utama website (namakan semula daripada portfolio_hanis.html)
├── netlify.toml     # Fail konfigurasi automatik untuk Netlify
└── README.md        # Panduan projek ini
```

> **Nota Penting:** Netlify mencari fail bernama **`index.html`** sebagai halaman utama. Pastikan anda menamakan semula fail `portfolio_hanis.html` kepada **`index.html`**.

---

## ⚙️ Keperluan Teknikal

- **Tiada `package.json` diperlukan:** Projek ini ialah laman web statik (HTML, CSS, dan JavaScript dalam satu fail).
- **Tiada *build command* diperlukan:** Semua pustaka (Tailwind CSS, Google Fonts, Tone.js) dimuatkan terus melalui CDN.

---

## 🚀 Langkah-Langkah Menerbitkan ke GitHub & Netlify

### Bahagian 1: Muat Naik ke GitHub
1. Log masuk ke akaun [GitHub](https://github.com/) anda.
2. Klik butang **New** untuk mencipta repositori baharu (contoh nama: `portfolio-teacher-hanis`).
3. Pilih **Public** dan klik **Create repository**.
4. Klik pautan **uploading an existing file**.
5. Seret dan lepaskan ketiga-tiga fail (`index.html`, `netlify.toml`, dan `README.md`) ke dalam kotak muat naik.
6. Klik **Commit changes**.

### Bahagian 2: Deploy di Netlify
1. Log masuk ke [Netlify](https://www.netlify.com/) menggunakan akaun GitHub anda.
2. Klik **Add new site** → **Import an existing project**.
3. Pilih **Deploy with GitHub**.
4. Cari dan pilih repositori `portfolio-teacher-hanis`.
5. Pada bahagian tetapan *build*, biarkan seperti berikut (atau ia akan dikesan secara automatik melalui `netlify.toml`):
   - **Build command:** *(biarkan kosong)*
   - **Publish directory:** `.` *(atau biarkan kosong)*
6. Klik **Deploy site**.
7. Dalam beberapa saat, laman web anda akan terus aktif dan sedia dikongsi!

---

## ✨ Ciri-Ciri Dikekalkan
- Permainan platformer 2D dengan kawalan papan kekunci (Arrow/WASD, Space, E) dan kawalan sentuhan mudah alih.
- 4 Checkpoint Interaktif: Biografi Diri, Falsafah Pengajaran, Portfolio Projek, dan Refleksi Kendiri.
- Mod suntingan kandungan terus di dalam pelayar (disimpan dalam `localStorage`).
- Peta Portfolio (*Fast Travel*), Pause Menu, Audio Retro (Tone.js), dan Skrin Kemenangan dengan konfeti.