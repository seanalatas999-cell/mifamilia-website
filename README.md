# MiFamilia Padel Website

Website promosi elegan untuk MiFamilia Padel dengan design terra kota (coklat-merah bata).

## 📁 Struktur Folder

```
mifamilia website/
├── index.html          # File utama website
├── images/             # Folder untuk menyimpan foto
│   ├── lapangan1.jpg
│   ├── lapangan2.jpg
│   ├── event.jpg
│   ├── coaching.jpg
│   ├── community.jpg
│   ├── fasilitas.jpg
│   └── about.jpg
└── README.md           # File ini
```

## 🎨 Design Features

- **Warna Terra Kota**: Coklat (#8B4513), Merah Bata (#A0522D), Gold (#D4AF37)
- **Responsive Design**: Tampil sempurna di desktop, tablet, dan mobile
- **Modern UI**: Gradient backgrounds, smooth animations, elegant typography
- **Sections**:
  - Hero Section dengan CTA
  - Features (6 keunggulan)
  - Packages (3 tier membership)
  - Gallery (6 foto)
  - About Section
  - Contact Section
  - Footer

## 📸 Cara Menambahkan Foto

### 1. Siapkan Foto Anda
- Letakkan foto di folder `images/`
- Nama file yang disarankan:
  - `lapangan1.jpg` - Foto lapangan 1
  - `lapangan2.jpg` - Foto lapangan 2
  - `event.jpg` - Foto event/tournament
  - `coaching.jpg` - Foto coaching
  - `community.jpg` - Foto komunitas
  - `fasilitas.jpg` - Foto fasilitas
  - `about.jpg` - Foto untuk section about

### 2. Update HTML
Buka `index.html` dan cari bagian gallery:

```html
<!-- Gallery Section -->
<div class="gallery-item">
    <img src="images/lapangan1.jpg" alt="Lapangan 1">
</div>
```

Ganti `src="images/lapangan1.jpg"` dengan path foto Anda.

### 3. Update About Section
Cari bagian about:

```html
<div class="about-image">
    <img src="images/about.jpg" alt="MiFamilia">
</div>
```

## 🔧 Cara Membuka Website

### Opsi 1: Buka di Browser
1. Buka file `index.html` dengan double-click
2. Atau klik kanan → Open with → Browser

### Opsi 2: Local Server (Recommended)
```bash
# Jika punya Python
cd ~/Documents/mifamilia\ website
python -m http.server 8000

# Buka browser: http://localhost:8000
```

## ✏️ Cara Edit Konten

### Edit Teks
Buka `index.html` dengan text editor (VS Code, Notepad++, dll):

- **Judul Hero**: Cari `<h1>MiFamilia Padel</h1>`
- **Subtitle**: Cari `<p class="subtitle">Komunitas Padel Terbaik...</p>`
- **Paket Harga**: Cari `<div class="package-price">Rp 299K</div>`
- **Kontak**: Cari section `<!-- Contact Section -->`

### Edit Warna
Cari `:root` di bagian `<style>`:

```css
:root {
    --terra-dark: #2d1410;      /* Coklat gelap */
    --terra-main: #8B4513;      /* Coklat utama */
    --terra-light: #A0522D;     /* Coklat terang */
    --terra-accent: #CD7F32;    /* Bronze accent */
    --terra-gold: #D4AF37;      /* Gold */
    --terra-cream: #F5E6D3;     /* Cream background */
}
```

## 📱 Responsive Breakpoints

Website otomatis menyesuaikan untuk:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (<768px)

## 🚀 Fitur Interaktif

- ✅ Smooth scroll navigation
- ✅ Hover effects pada cards
- ✅ Gradient text dan backgrounds
- ✅ Animations pada load
- ✅ Mobile-friendly menu
- ✅ CTA buttons yang eye-catching

## 📝 Customization Tips

### 1. Ubah Logo
```html
<div class="logo">🎾 MiFamilia</div>
```
Ganti emoji atau text sesuai keinginan.

### 2. Ubah Paket
Cari section `<!-- Packages Section -->` dan edit:
- Nama paket
- Harga
- Fitur-fitur

### 3. Tambah Social Media
Di footer, update social links:
```html
<div class="social-links">
    <a href="https://facebook.com/mifamilia">f</a>
    <a href="https://instagram.com/mifamilia">ig</a>
    <a href="https://twitter.com/mifamilia">tw</a>
    <a href="https://wa.me/6281234567890">wa</a>
</div>
```

## 🎯 Next Steps

1. ✅ Siapkan foto-foto berkualitas
2. ✅ Letakkan di folder `images/`
3. ✅ Update path foto di HTML
4. ✅ Edit konten (teks, harga, kontak)
5. ✅ Test di berbagai device
6. ✅ Deploy ke hosting

## 📞 Support

Untuk bantuan lebih lanjut, hubungi:
- Email: info@mifamilia.com
- WhatsApp: +62 812 3456 7890

---

**Created with ❤️ for MiFamilia Padel**
