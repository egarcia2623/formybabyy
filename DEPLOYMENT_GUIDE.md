# 💖 Anniversary Website — Complete Deployment Guide

## ✅ What's Included

Your romantic anniversary website has all these features:
- 🌟 Loading screen with floating hearts
- 🔒 Password screen (password: `ourlove`)
- 🌹 Cinematic hero with typewriter effect
- 📱 Dating app animation (How We Met)
- 💌 Animated love letter with envelope
- 📅 Relationship timeline
- 📷 Photo gallery with lightbox
- 💕 12 "Why I Love You" flip cards
- 🎵 Music player (Chasing Cars)
- ⏳ Live countdown to next anniversary
- 🎁 Surprise button with confetti
- ✨ Custom cursor, stars background, floating petals

---

## 📁 Project Structure

```
anniversary-website/
├── public/
│   ├── images/       ← Add your photos here (photo1.jpg ... photo8.jpg)
│   └── music/        ← Add chasing-cars.mp3 here
├── src/
│   ├── components/   ← All React components
│   └── App.jsx       ← Main app
├── vercel.json       ← Vercel config
├── netlify.toml      ← Netlify config
└── package.json
```

---

## 🖼️ How to Add Photos

1. Open the `public/images/` folder
2. Add your photos with these names:
   - `photo1.jpg` through `photo8.jpg`
3. Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`
4. If you add fewer than 8 photos, the rest show a placeholder

**To change captions:** Edit `src/components/PhotoGallery.jsx` — find the `PHOTOS` array at the top.

---

## 🎵 How to Add Music

1. Get `Chasing Cars` by Snow Patrol (MP3 format)
2. Rename it to `chasing-cars.mp3`
3. Place it in `public/music/chasing-cars.mp3`
4. The player will automatically use it

**To use a different song:** Edit `src/components/MusicPlayer.jsx` — change the `src` in the `<audio>` tag.

---

## 🗓️ How to Change the Anniversary Date

Open `src/components/CountdownSection.jsx` and find this line near the top:

```javascript
const ANNIVERSARY_DATE = new Date('2026-01-01T00:00:00');
```

Change `2026-01-01` to your actual anniversary date (YYYY-MM-DD format).

---

## 🔑 How to Change the Password

Open `src/components/PasswordScreen.jsx` and find:

```javascript
const PASSWORD = 'ourlove';
```

Change `ourlove` to any word you want.

---

## 🚀 Deployment Options

### Option 1: Vercel (EASIEST — Recommended)

1. Create a free account at [vercel.com](https://vercel.com)
2. Install Vercel CLI: `npm install -g vercel`
3. Inside your project folder, run: `vercel`
4. Follow the prompts (accept all defaults)
5. Your site goes live at: `https://your-project.vercel.app`

**OR drag-and-drop deploy:**
1. Run `npm run build` in your project folder
2. Go to [vercel.com/new](https://vercel.com/new)
3. Drag the `dist/` folder into the browser
4. Done! Get your public link instantly.

---

### Option 2: Netlify (Also Very Easy)

1. Create a free account at [netlify.com](https://netlify.com)
2. Run `npm run build`
3. Go to [app.netlify.com](https://app.netlify.com)
4. Drag the `dist/` folder to "Deploy manually"
5. Your site goes live at: `https://random-name.netlify.app`

**Custom domain on Netlify:**
- Go to Site Settings → Domain Management → Add custom domain

---

### Option 3: GitHub Pages

1. Push your project to a GitHub repository
2. Run `npm run build`
3. Install gh-pages: `npm install --save-dev gh-pages`
4. Add to `package.json` scripts:
   ```json
   "deploy": "gh-pages -d dist"
   ```
5. Run `npm run deploy`
6. Go to repo Settings → Pages → Select `gh-pages` branch
7. Your site lives at: `https://yourusername.github.io/repo-name`

---

## 💻 Running Locally (for testing)

```bash
# Install dependencies (first time only)
npm install

# Start development server
npm run dev

# Open http://localhost:5173 in your browser
```

---

## 📱 Mobile Compatibility

The website is tested and works on:
- ✅ iPhone Safari
- ✅ Android Chrome
- ✅ iPad/Tablets
- ✅ Desktop Chrome, Firefox, Edge, Safari

---

## 🎨 Customization Tips

### Change names:
- Search the `src/` folder for placeholder text like "My Love" and replace

### Change colors:
- Open `src/index.css` — edit the CSS variables at the top (`--rose`, `--gold`, etc.)

### Change the love letter:
- Open `src/components/LoveLetterSection.jsx` — find `LETTER_TEXT` at the top

### Change "Why I Love You" reasons:
- Open `src/components/WhyILoveYouSection.jsx` — edit the `REASONS` array

### Change timeline events:
- Open `src/components/TimelineSection.jsx` — edit the `TIMELINE` array

---

## 💡 Getting a Public Link

After deploying to Vercel or Netlify:
1. You get a URL like `https://your-site.vercel.app`
2. This link works on **any device, any browser, worldwide**
3. Share it via text, WhatsApp, email — she just opens the link!
4. You can also set a custom domain (e.g., `ourlove.com`) for extra romance

---

Made with ❤️ — Happy Anniversary!
