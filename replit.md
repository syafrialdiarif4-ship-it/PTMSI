# PTMSI Sumatera Barat Website

## Overview
Website resmi PTMSI (Persatuan Tenis Meja Seluruh Indonesia) Provinsi Sumatera Barat. Website ini dikonversi dari React.js/TypeScript/Tailwind ke HTML/CSS/JavaScript murni tanpa build tools.

## Project Structure
```
/
├── index.html              # Halaman Beranda
├── profil.html             # Halaman Profil
├── atlet-pelatih.html      # Halaman Atlet & Pelatih
├── kejuaraan.html          # Halaman Kejuaraan & Event
├── pembinaan.html          # Halaman Program Pembinaan
├── klub.html               # Halaman Klub & Pengurus
├── berita.html             # Halaman Berita
├── galeri.html             # Halaman Galeri
├── dokumen.html            # Halaman Dokumen & Regulasi
├── ranking.html            # Halaman Ranking Atlet
├── layanan.html            # Halaman Layanan Online
├── kontak.html             # Halaman Kontak
├── styles/
│   └── style.css           # CSS utama (2200+ baris)
├── scripts/
│   └── app.js              # JavaScript interaktivitas
├── server.py               # HTTP server Python
├── favicon.svg             # Favicon SVG
└── replit.md               # Dokumentasi
```

## Recent Changes (Dec 2024)
- Konversi lengkap dari React/TypeScript/Tailwind ke HTML/CSS/JS murni
- 12 halaman HTML dibuat untuk menggantikan React Router
- Semua komponen JSX diubah ke HTML semantik
- Tailwind CSS classes dikonversi ke CSS murni dengan CSS custom properties
- Animasi framer-motion diubah ke CSS animations + Intersection Observer API
- Lucide icons diganti dengan inline SVG
- Mobile responsive menu menggunakan vanilla JavaScript

## Key Conversions from React

### React Router → Multipage HTML
Sebelum (React):
```jsx
<Route path="/profil" element={<Profil />} />
```
Sesudah (HTML):
```html
<a href="profil.html">Profil</a>
```

### JSX Components → HTML Elements
Sebelum (React):
```jsx
<Button variant="primary">Daftar</Button>
```
Sesudah (HTML):
```html
<button class="btn btn-primary">Daftar</button>
```

### Tailwind → CSS Custom Properties
Sebelum (Tailwind):
```jsx
className="bg-primary text-primary-foreground"
```
Sesudah (CSS):
```css
:root {
  --primary: #dc2626;
  --primary-foreground: #ffffff;
}
.btn-primary {
  background-color: var(--primary);
  color: var(--primary-foreground);
}
```

### framer-motion → CSS + Intersection Observer
Sebelum (React):
```jsx
<motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} />
```
Sesudah (JS):
```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => entry.target.classList.add('visible'));
});
```

## Running the Project
```bash
python server.py
```
Server berjalan di http://0.0.0.0:5000

## Tech Stack
- HTML5 (semantic markup)
- CSS3 (custom properties, flexbox, grid, animations)
- Vanilla JavaScript (ES6+)
- Python http.server (development server)

## Features
- Responsive design (mobile, tablet, desktop)
- Mobile hamburger menu dengan animasi
- Scroll-triggered animations (fade-up, fade-in-left/right)
- Lightbox untuk galeri gambar
- Active navigation highlighting
- Button ripple effects