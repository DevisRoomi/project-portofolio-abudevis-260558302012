# Website Portofolio — Abu Devis Jalaluddin Rumi

🌐 **Live Demo:** [https://www.devisrumi.my.id/](https://www.devisrumi.my.id/)

Website portofolio personal dan arsip karya proyek rekayasa perangkat lunak milik **Abu Devis Jalaluddin Rumi** (NIM `260558302012` — Politeknik IDN).

Dirancang dengan gaya editorial modern, animasi *scroll-driven* menggunakan **GSAP ScrollTrigger**, *smooth scrolling* dengan **Lenis**, serta tata letak responsif berbasis **React + TypeScript + Tailwind CSS**.

---

## ✨ Fitur Utama

- **Multilingual Preloader** — Animasi pembuka interaktif sebelum masuk ke halaman utama.
- **Floating Capsule Navbar** — Navigasi melayang yang ringkas untuk berpindah antar bagian halaman.
- **Alur Cerita (Story-First Flow)**:
  - **Hero** — Pengenalan diri dengan tipografi editorial dan efek *marquee*.
  - **About** — Profil singkat dan latar belakang pengembangan perangkat lunak.
  - **The Nexus** — Transisi visual interaktif berbasis *horizontal scroll*.
  - **Selected Works** — Showcase 8 proyek pilihan (*Pentacart, Basoku, Tahfidz, Jarvis, Duitin, Matchaverse, E-Report, CapyQuest*) lengkap dengan modal detail inspektor proyek.
  - **Skills** — Daftar keahlian dan teknologi yang dikuasai.
  - **Contact** — Informasi kontak dan tautan untuk terhubung.
- **Smooth Scrolling & Scroll Choreography** — Pengalaman gulir halus menggunakan Lenis yang tersinkronisasi dengan GSAP ScrollTrigger.

---

## 🛠️ Teknologi yang Digunakan

| Kategori | Teknologi |
| --- | --- |
| **Framework & Library** | React 19, TypeScript 5.7 |
| **Build Tool** | Vite 6 |
| **Styling** | Tailwind CSS 3.4, PostCSS, Autoprefixer |
| **Animasi & Smooth Scroll** | GSAP 3.12 (`ScrollTrigger`), Lenis 1.1 |
| **Ikon** | Lucide React |
| **Deployment** | Vercel (`vercel.json`) |

---

## 📁 Struktur Folder

```text
project-portofolio-abudevis-260558302012/
├── public/                     # Aset statis publik (gambar, logo, favicon)
├── src/
│   ├── components/             # Komponen UI reusable (Preloader, Header, Cards, Modal, dll.)
│   ├── data/                   # Data statis proyek & konten portofolio
│   ├── hooks/                  # Custom React hooks (useLenis, dll.)
│   ├── sections/               # Bagian utama halaman (Hero, About, Nexus, Work, Skills, Contact)
│   ├── types/                  # Definisi tipe TypeScript
│   ├── App.tsx                 # Komponen root & alur utama aplikasi
│   ├── index.css               # Konfigurasi gaya global & Tailwind
│   └── main.tsx                # Entry point React
├── index.html                  # Template HTML utama
├── package.json                # Daftar dependensi dan script npm
├── tailwind.config.ts          # Konfigurasi tema & warna Tailwind CSS
├── tsconfig.json               # Konfigurasi compiler TypeScript
├── vercel.json                 # Konfigurasi routing & header untuk Vercel
└── vite.config.ts              # Konfigurasi bundler Vite
```

---

## 🚀 Langkah Instalasi & Menjalankan Project

### Prasyarat

Pastikan perangkat sudah terinstal:
- **Node.js** versi 18 atau lebih baru
- **npm** (termasuk dalam instalasi Node.js)

### 1. Clone Repository

```bash
git clone https://github.com/DevisRoomi/project-portofolio-abudevis-260558302012.git
cd project-portofolio-abudevis-260558302012
```

### 2. Install Dependensi

```bash
npm install
```

### 3. Jalankan Mode Development

```bash
npm run dev
```

Setelah server berjalan, buka browser dan akses:

```text
http://localhost:5180
```

### 4. Perintah Lainnya

```bash
# Mengecek error tipe TypeScript
npm run lint

# Build aplikasi untuk production (output di folder dist/)
npm run build

# Melihat hasil build production secara lokal
npm run preview
```

---

## 👤 Identitas Mahasiswa

- **Nama:** Abu Devis Jalaluddin Rumi
- **NIM:** 260558302012
- **Live Website:** [https://www.devisrumi.my.id/](https://www.devisrumi.my.id/)
- **GitHub:** [@DevisRoomi](https://github.com/DevisRoomi)
