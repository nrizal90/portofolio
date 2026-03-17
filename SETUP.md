# 🎨 Setup & Customization Guide

Panduan lengkap untuk mengustomisasi portfolio Anda sesuai kebutuhan.

## 1️⃣ Ganti Informasi Pribadi

### Update Nama & Bio
Edit file `src/pages/Home.vue`:

```vue
<h1 class="text-5xl font-bold text-gray-900 dark:text-white mb-4">
  Halo, Saya [NAMA ANDA]  <!-- Ganti di sini -->
</h1>
<p class="text-xl text-gray-600 dark:text-gray-300 mb-8 max-w-2xl">
  [DESKRIPSI SINGKAT ANDA]  <!-- Ganti di sini -->
</p>
```

### Update Tentang Saya
Edit file `src/pages/About.vue`:
- Ganti profil singkat di section "Profil Singkat"
- Update pengalaman kerja di "Pengalaman"
- Update pendidikan di "Edukasi"
- Update skills dengan rating yang sesuai

### Update Proyek
Edit file `src/pages/Projects.vue` - di array `projects`:

```javascript
{
  id: 1,
  title: 'Nama Proyek',
  description: 'Deskripsi proyek Anda',
  emoji: '🚀',  // Ganti emoji
  technologies: ['Vue.js', 'Express'],
  tags: ['Vue.js', 'Full Stack']
}
```

### Update Blog
Edit file `src/pages/Blog.vue` - di array `posts`:

```javascript
{
  id: 1,
  title: 'Judul Artikel',
  excerpt: 'Ringkasan artikel',
  date: new Date('2024-03-15'),
  readTime: 5,
  author: 'Nama Anda',
  tags: ['Vue.js', 'JavaScript'],
  category: 'Technical'
}
```

### Update Kontak
Edit file `src/pages/Contact.vue`:
- Email: Ganti `email@example.com`
- Telepon: Ganti `+62 81 2345 6789`
- Lokasi: Ganti `Jakarta, Indonesia`

## 2️⃣ Tambah Foto Profil

1. Letakkan foto Anda di folder `src/assets/` (misal: `profile.jpg`)
2. Di `src/pages/Home.vue`, ganti:

```vue
<div class="w-24 h-24 bg-blue-500 rounded-full mb-6 flex items-center justify-center">
  <span class="text-4xl">👨‍💻</span>  <!-- Ganti dengan foto -->
</div>
```

Menjadi:

```vue
<img 
  src="@/assets/profile.jpg" 
  alt="Profil" 
  class="w-24 h-24 rounded-full mb-6 object-cover"
/>
```

## 3️⃣ Update Social Media Links

Edit di **4 tempat**:

### 1. Header.vue
```vue
<a href="https://github.com/username" class="...">
  <span class="text-lg">🐙</span>
</a>
```

### 2. Footer.vue
```vue
<a href="https://github.com/username" class="...">
  <span>🐙</span>
</a>
```

### 3. Home.vue
```vue
<a href="https://github.com/username" class="...">
  <span class="text-lg">🐙</span>
</a>
```

### 4. Contact.vue
```vue
<a href="https://github.com/username" class="...">
  <span class="text-xl">🐙</span>
</a>
```

**Links yang perlu diupdate:**
- 🐙 GitHub: `https://github.com/username`
- 𝕏 Twitter: `https://twitter.com/username`
- 💼 LinkedIn: `https://linkedin.com/in/username`
- 📸 Instagram: `https://instagram.com/username`

## 4️⃣ Tambah Download CV/Resume

1. Letakkan file CV di folder `public/` (misal: `cv.pdf`)
2. Di `src/pages/Home.vue`, update link:

```vue
<a href="/cv.pdf" class="px-6 py-3 border ...">
  Download CV
</a>
```

## 5️⃣ Customize Warna & Tema

Edit file `tailwind.config.js`:

```javascript
theme: {
  extend: {
    colors: {
      primary: "#3b82f6",        // Warna utama
      dark: "#1f2937",           // Warna dark mode
      // Tambah warna custom lainnya
    },
  },
},
```

Contoh warna populer:
- Blue: `#3b82f6`
- Purple: `#8b5cf6`
- Pink: `#ec4899`
- Green: `#10b981`

## 6️⃣ Update Meta Tags (SEO)

Edit `index.html`:

```html
<meta name="description" content="Portofolio profesional [Nama Anda]">
<meta name="keywords" content="developer, vue, javascript, portfolio">
<meta name="author" content="Nama Anda">
<title>[Nama Anda] | Developer Portfolio</title>
```

## 7️⃣ Customize Deskripsi Footer

Edit `src/components/Footer.vue`:

```vue
<p class="text-gray-600 dark:text-gray-400">
  Deskripsi singkat tentang Anda yang akan ditampilkan di footer
</p>
```

## 🎨 Tips Desain

### Font
Tailwind menggunakan system fonts default. Untuk custom font:

1. Edit `src/App.vue`:
```css
@import url('https://fonts.googleapis.com/css2?family=[Font]:wght@400;700&display=swap');

html {
  font-family: '[Font]', sans-serif;
}
```

2. Update `tailwind.config.js`:
```javascript
theme: {
  fontFamily: {
    sans: ['[Font]', 'sans-serif'],
  },
}
```

### Dark Mode
Dark mode otomatis toggle dengan button di Header. Data tersimpan di localStorage.
Untuk force dark mode by default, update `App.vue`:

```javascript
mounted() {
  localStorage.setItem('darkMode', 'true')
  document.documentElement.classList.add('dark')
}
```

## 📱 Testing

1. **Desktop** - Lihat di browser normal
2. **Mobile** - Buka DevTools (F12) > Toggle Device Toolbar
3. **Dark Mode** - Klik tombol moon/sun di header

## ✅ Checklist Sebelum Deploy

- [ ] Update semua nama dan informasi pribadi
- [ ] Tambahkan foto profil
- [ ] Update social media links di 4 tempat
- [ ] Update blog posts/projects dengan data real
- [ ] Test di mobile dan dark mode
- [ ] Update CV/Resume di public folder
- [ ] Check spelling dan grammar
- [ ] Test semua navigation links

## 🚀 Siap Deploy!

Setelah semua customize, ikuti panduan deployment di README.md:
- GitHub Pages (FREE)
- Vercel (Recommended)
- Netlify

---

**Questions? Cek README.md untuk deployment guide! 🎉**
