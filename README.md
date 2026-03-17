# 🎨 Personal Portfolio Website

Website portofolio pribadi yang dibangun dengan **Vue 3**, **Vite**, dan **Tailwind CSS**. 
Modern, responsive, dan mendukung dark mode!

## ✨ Fitur

- ✅ **Home Page** - Hero section dan featured projects
- ✅ **About Page** - Profil, skills, dan pengalaman kerja
- ✅ **Projects** - Showcase portofolio dengan filter kategori
- ✅ **Blog** - Artikel dengan search functionality
- ✅ **Contact** - Form kontak dan informasi sosial media
- ✅ **Dark Mode** - Toggle dark/light mode dengan penyimpanan lokal
- ✅ **Responsive Design** - Mobile-friendly di semua device
- ✅ **Routing** - Vue Router untuk navigasi seamless

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ dan npm

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build untuk production
npm run build
```

Server akan berjalan di `http://localhost:5173/`

## 📁 Project Structure

```
src/
├── components/        # Reusable components
│   ├── Header.vue
│   └── Footer.vue
├── pages/             # Page components
│   ├── Home.vue
│   ├── About.vue
│   ├── Projects.vue
│   ├── Blog.vue
│   └── Contact.vue
├── router/            # Vue Router config
│   └── index.js
├── assets/            # Images, fonts, etc
├── App.vue            # Root component
├── main.js            # App entry point
└── style.css          # Tailwind CSS
```

## 🎯 Customization

### Ganti Nama dan Informasi

1. **Home.vue** - Update nama dan deskripsi di hero section
2. **About.vue** - Update pengalaman, edukasi, dan skills
3. **Projects.vue** - Add/update project data di array `projects`
4. **Blog.vue** - Add/update blog posts di array `posts`
5. **Contact.vue** - Update email, telepon, dan social media links
6. **Header.vue** & **Footer.vue** - Update nama dan links

### Add Profile Picture

1. Letakkan gambar di folder `src/assets/`
2. Update di `Home.vue` sesuai kebutuhan:
```vue
<img src="@/assets/your-image.jpg" class="w-24 h-24 rounded-full" />
```

### Update Social Links

Cari dan ganti URL social media di:
- `Header.vue` - Social links di hero
- `Footer.vue` - Social links di footer
- `Contact.vue` - Social links di contact section

## 🌐 Deployment

### Deploy ke GitHub Pages

1. **Setup repository**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/portofolio.git
git push -u origin main
```

2. **Update vite.config.js**
```javascript
export default {
  base: '/portofolio/', // Ganti dengan nama repo Anda
}
```

3. **Install gh-pages**
```bash
npm install --save-dev gh-pages
```

4. **Update package.json scripts**
```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "deploy": "npm run build && npx gh-pages -d dist"
}
```

5. **Deploy**
```bash
npm run deploy
```

Website akan live di: `https://username.github.io/portofolio/`

### Deploy ke Vercel

1. Push code ke GitHub
2. Buka [Vercel.com](https://vercel.com)
3. Klik "New Project" dan select your repository
4. Vercel akan auto-detect Vue.js project
5. Click "Deploy"

Website akan live di `https://your-project.vercel.app`

### Deploy ke Netlify

1. Push code ke GitHub
2. Buka [Netlify.com](https://netlify.com)
3. Klik "New site from Git"
4. Select your repository
5. Setup:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Click "Deploy"

## 🛠️ Available Scripts

```bash
# Development server
npm run dev

# Build untuk production
npm run build

# Preview production build locally
npm run preview

# Deploy ke GitHub Pages (setelah setup)
npm run deploy
```

## 📦 Technologies Used

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **Tailwind CSS** - Utility-first CSS framework
- **Vue Router** - Client-side routing
- **PostCSS** - CSS transformations

## 🎓 Tips

1. **Personalisasi Color Scheme** - Edit di `tailwind.config.js`
2. **Tambah Resume/CV** - Letakkan file di `public/` folder
3. **Custom Domain** - Gunakan custom domain di Vercel/Netlify settings
4. **SEO Optimization** - Update meta tags di `index.html`

## 📝 License

Free to use untuk personal portfolio!

## 🤝 Support

Jika ada pertanyaan, silakan buka issue atau hubungi saya melalui form contact di website.

---

**Happy coding! 🚀**
