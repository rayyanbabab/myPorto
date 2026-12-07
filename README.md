# Personal Portfolio Website

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-GreenSock-88CE02?style=flat&logo=greensock&logoColor=white)
![Three.js](https://img.shields.io/badge/React_Three_Fiber-000000?style=flat&logo=three.js&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Deskripsi Project
Website ini berfungsi sebagai identitas digital (*personal branding*) **Rayyan Ammar Fadhillah** yang memuat:
* **Showcase Project:** Galeri proyek-proyek unggulan yang saya kerjakan.
* **Informasi Profesional:** Riwayat pendidikan, pengalaman, dan pencapaian.
* **Tech Stack:** Visualisasi teknologi dan tools yang dikuasai.
* **Guestbook & Interaksi:** Halaman buku tamu, maskot adaptif tema, serta sarana kontak dan akses CV.

## 🛠️ Tech Stack
Teknologi modern yang digunakan dalam pengembangan:
* **Frontend Framework:** React.js & React Router
* **Build Tool:** Vite
* **Styling:** Tailwind CSS (untuk layout responsif dan modern)
* **3D & Physics:** Three.js, React Three Fiber (`@react-three/fiber`, `@react-three/drei`), dan Rapier (`@react-three/rapier`)
* **Animation:** GSAP (GreenSock Animation Platform) & Framer Motion
* **Icons & Assets:** Lucide React & Custom SVG

## 🚀 Fitur Utama
* **Hero Section Interaktif**: Animasi pembuka menggunakan GSAP dan efek teks (*SplitText*/*ShinyText*).
* **Animasi 3D & Fisika Interaktif**: Elemen visual 3D serta kartu interaktif (*card flip* & *orbit cards*).
* **Theme-Adaptive Mascot & Guestbook**: Maskot adaptif tema terang/gelap dan fitur buku tamu.
* **Custom Cursor**: Kursor kustom untuk meningkatkan pengalaman pengguna (UX).
* **Project Gallery & Responsive Design**: Tampilan optimal di Desktop, Tablet, dan Mobile.
* **Downloadable CV**: Fitur akses langsung ke dokumen Curriculum Vitae.

## 📁 Struktur Folder
Gambaran struktur direktori utama project ini:

```text
myPorto/
├── public/
│   ├── img/               # Aset gambar (Project, Logo Tech Stack, Foto Profil)
│   ├── music/             # Aset audio latar
│   ├── orbit-cards/       # Aset kartu interaktif
│   └── file/              # Dokumen publik (CV.pdf)
├── src/
│   ├── assets/            # Aset statis komponen
│   ├── components/        # Komponen UI (Hero, Navbar, Footer, Guestbook, dll)
│   ├── constants/         # Data statis (list project, sosmed, dll)
│   ├── context/           # Context state (tema, audio, dll)
│   ├── data/              # Data konten portofolio
│   ├── hooks/             # Custom React hooks
│   ├── App.jsx            # Komponen utama aplikasi
│   ├── main.jsx           # Entry point React
│   └── index.css          # Global style & Tailwind directives
├── index.html             # HTML entry point
├── vite.config.js         # Konfigurasi Vite
└── package.json           # Daftar dependensi project
```

## ⚙️ Instalasi & Setup

### Prasyarat
* Node.js (versi LTS disarankan)
* NPM atau PNPM

### Langkah Instalasi

1. **Clone Repository**
   ```bash
   git clone https://github.com/rayyanbabab/myPorto.git
   cd myPorto
   ```

2. **Instal Dependensi**
   ```bash
   npm install
   # atau jika menggunakan pnpm
   pnpm install
   ```

3. **Jalankan Mode Development**
   ```bash
   npm run dev
   ```
   Website akan berjalan di `http://localhost:5173` (port default Vite).

4. **Build untuk Production**
   ```bash
   npm run build
   ```

## 📄 Lisensi
Project ini dilisensikan di bawah **MIT License**. Lihat berkas [`LICENSE`](LICENSE) untuk detail lengkap.

---

_© 2026 Hak cipta milik pengembang [Rayyan Ammar Fadhillah](https://github.com/rayyanbabab)._
