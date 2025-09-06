# Admin Template Bootstrap 5

Banyak template admin yang bagus tapi berbayar untuk fitur lengkapnya. Jadi, saya memutuskan untuk membuat template admin saya sendiri.  
Bukan karena butuh, tapi karena saya **bisa**.  
**Rawwwwr.**

---

## 🚀 Prerequisite

Sebelum memulai, pastikan kamu sudah menyiapkan:

1. **Node.js** – untuk menginstall Bootstrap 5.
2. **VS Code** – dengan ekstensi **HTML CSS Support**.
3. Niat baik dan kopi secukupnya. ☕

---

## 📂 Struktur Proyek

Struktur awal project setelah initial setup:

```
.
├── .vscode/                # Konfigurasi VS Code
├── node_modules/           # Dependencies yang diinstall Node.js
├── src/
│   ├── assets/
│   │   ├── css/
│   │   │   ├── main.css    # CSS hasil compile dari SCSS
│   │   │   └── main.scss   # File SCSS utama
│   │   └── js/
│   │       └── bootstrap.bundle.min.js
│   └── index.html          # Halaman utama
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Setup Project

1. Clone repositori (atau download zip):

   ```bash
   git clone <repo-url>
   cd <nama-folder>
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Jalankan development server (opsional jika pakai tool seperti live-server):

   ```bash
   npx live-server src
   ```

   atau cukup buka `src/index.html` di browser.

---

## 🛠️ Pengembangan

- Edit file **SCSS** di `src/assets/css/main.scss`.
- Compile SCSS ke CSS dengan:

  ```bash
  npx sass src/assets/css/main.scss src/assets/css/main.css
  ```

- Edit script di `src/assets/js/` sesuai kebutuhan.

---

## 🎯 Catatan

- Project ini menggunakan **Bootstrap 5** dengan file dari **CDN** maupun versi lokal (bootstrap.bundle.min.js).
- Masih tahap awal/initial setup, belum ada komponen kompleks.
- Dibuat untuk belajar dan eksplorasi, bukan untuk produksi.

---

Made with ❤️ and a bit of **rawr**.
