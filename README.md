# 🎬 MovieFlix Pro — Full Movie Streaming Website

A fully functional, Netflix-inspired movie streaming website built with pure HTML, CSS, and JavaScript. No frameworks needed — just open and use!

---

## 📁 Folder Structure

```
movieflix-pro/
├── index.html          ← Complete website (all-in-one file)
└── README.md           ← This file
```

> All CSS, JS, and HTML is bundled into one `index.html` file for simplicity and speed.

---

## ✅ Features Included

| Feature | Status |
|---|---|
| Homepage with Trending / Popular / Latest sections | ✅ |
| Hero Banner with auto-rotation | ✅ |
| Live Search with suggestions | ✅ |
| Movie Categories (Action, Comedy, Horror, etc.) | ✅ |
| Movie Detail Modal with Trailer (YouTube embed) | ✅ |
| IMDB-style rating + User star rating | ✅ |
| Watch & Download buttons | ✅ |
| Login / Signup system (localStorage) | ✅ |
| Admin Panel (Upload / Edit / Delete movies) | ✅ |
| Dark Mode UI (Netflix-style) | ✅ |
| Mobile Responsive | ✅ |
| SEO meta tags | ✅ |
| Ad Banner sections | ✅ |
| Continue Watching | ✅ |
| Favorites / Watchlist | ✅ |
| Smooth animations & hover effects | ✅ |

---

## 🔐 Admin Panel Access

To access the Admin Panel:
- **Email:** `admin@movieflix.com`
- **Password:** `admin123`

Then click **Admin Panel** in the nav or user menu.

In the Admin Panel you can:
- Upload new movies (title, poster URL, trailer ID, category, rating, etc.)
- Edit existing movies
- Delete movies
- View stats (total movies, avg rating, top genre)

---

## 🚀 Deployment Options

### Option 1 — Open Locally (Fastest)
Just double-click `index.html` — it works immediately in any browser.

---

### Option 2 — GitHub Pages (Free hosting)

1. Create a GitHub account at https://github.com
2. Create a new repository (e.g. `movieflix-pro`)
3. Upload `index.html` to the repository
4. Go to **Settings → Pages**
5. Set source to **main branch / root**
6. Your site will be live at: `https://yourusername.github.io/movieflix-pro`

---

### Option 3 — Netlify (Free, fast CDN)

1. Go to https://netlify.com and sign up free
2. Drag and drop the `movieflix-pro/` folder onto the Netlify dashboard
3. Your site is instantly live with a URL like `https://random-name.netlify.app`
4. Optional: Add a custom domain in Settings

---

### Option 4 — Vercel (Free)

```bash
# Install Vercel CLI
npm install -g vercel

# Go to project folder
cd movieflix-pro

# Deploy
vercel
```

Follow the prompts — your site will be live in seconds.

---

### Option 5 — Firebase Hosting (Google)

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize
firebase init hosting
# Choose: public directory = . (current folder)
# Single page app = No

# Deploy
firebase deploy
```

---

## 🔧 Customization Guide

### Add Real Movies
In `index.html`, find the `MOVIES_DB` array and add your movies:

```javascript
{
  id: 100,
  title: "Your Movie Title",
  year: 2024,
  genre: "Action",          // Action, Comedy, Horror, Romance, Thriller, Sci-Fi, Drama
  rating: 8.2,              // Out of 10
  duration: "2h 15m",
  desc: "Movie description here.",
  poster: "https://your-poster-url.jpg",
  backdrop: "https://your-backdrop-url.jpg",  // Wide image for hero
  trailer: "YOUTUBE_VIDEO_ID",                // e.g. n9xhJrPXop4
  watchUrl: "https://your-stream-link.com",
  trending: true,           // Show in trending section
  badge: "New"              // Optional badge text
}
```

### Change Admin Password
Find `const ADMIN_PASS = 'admin123';` and change it.

### Add Real Backend (Firebase)
To add persistent storage, replace `localStorage` calls with Firebase Firestore:

```bash
npm install firebase
```

Then initialize Firebase in a `<script>` tag and replace the localStorage read/write functions with Firestore operations.

---

## 📱 Mobile Support
The site is fully responsive and works on:
- 📱 Mobile (380px+)
- 📟 Tablet (768px+)  
- 💻 Desktop (1024px+)

---

## 📢 Ad Integration
Two ad banner sections are built in. To add real Google AdSense:

1. Sign up at https://adsense.google.com
2. Replace the `.ad-banner` div content with your AdSense code:

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXX" data-ad-slot="XXXXXXXX" data-ad-format="auto"></ins>
<script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
```

---

## 🛠 Tech Stack
- **Frontend:** Pure HTML5, CSS3, Vanilla JavaScript
- **Storage:** localStorage (upgrade to Firebase for production)
- **Fonts:** Bebas Neue + Outfit (Google Fonts)
- **Images:** TMDB API posters
- **Videos:** YouTube embed

---

## 📄 License
Free to use and modify for personal and commercial projects.
