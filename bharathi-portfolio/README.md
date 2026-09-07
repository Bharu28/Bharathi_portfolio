# Bharathi N — Portfolio Website

A premium dark editorial (black + crimson) portfolio site for Bharathi N,
Full Stack Developer & UI Designer.

## Project Structure

```
bharathi-portfolio/
├── index.html          Main page (all sections)
├── css/
│   └── style.css        All styles (colors, type, layout, responsive rules)
├── js/
│   └── script.js         Scroll reveal, sticky nav, mobile menu
├── assets/
│   └── images/           Put your photo and project screenshots here
└── README.md
```

## How to Run

No build tools needed — it's plain HTML/CSS/JS.

**Option 1 — Just open it**
Double-click `index.html` and it opens in your browser.

**Option 2 — Local server (recommended, avoids font/asset quirks)**
```bash
# Python
python3 -m http.server 8000
# then visit http://localhost:8000

# or with Node
npx serve .
```

**Option 3 — Deploy for free**
- Drag the whole `bharathi-portfolio` folder into [Netlify Drop](https://app.netlify.com/drop)
- Or push it to a GitHub repo and enable **GitHub Pages** (Settings → Pages → deploy from `main` branch)
- Or `vercel` CLI / import the repo on vercel.com — you already use Vercel per your resume, so this is the fastest path

## Adding Your Real Photo

Right now the hero section shows a placeholder (a simple line-art silhouette)
inside `.hero-portrait`.

1. Drop your photo into `assets/images/`, e.g. `assets/images/portrait.jpg`
   (a black-and-white or desaturated shot works best with this theme).
2. In `index.html`, find the `<div class="hero-portrait ...">` block and replace
   the inner `<svg>...</svg>` + `<div class="ph-label">...</div>` with:
   ```html
   <img src="assets/images/portrait.jpg" alt="Bharathi N">
   ```
3. In `css/style.css`, inside `.hero-portrait`, add:
   ```css
   .hero-portrait img{
     width:100%; height:100%; object-fit:cover;
     filter: grayscale(1) contrast(1.1) brightness(0.9);
   }
   ```
4. For the subtle red-lighting look from the brief, you can layer a soft red
   glow on top with an extra `::after` overlay using
   `background: radial-gradient(ellipse at 30% 20%, rgba(178,31,44,0.35), transparent 60%);`
   and `mix-blend-mode: overlay;`.

## Adding Real Project Screenshots

Each project card currently shows a styled placeholder block (`.p-thumb`)
with a text tag. To swap in real screenshots:

1. Save screenshots to `assets/images/` (e.g. `project-1.png`).
2. Replace `<div class="p-thumb g4" data-tag="ZEN IT TRIX 1.0"></div>` with:
   ```html
   <div class="p-thumb g4">
     <img src="assets/images/project-1.png" alt="Zen IT Trix 1.0 screenshot">
   </div>
   ```
3. Add this CSS so images fill the thumbnail nicely:
   ```css
   .p-thumb img{ width:100%; height:100%; object-fit:cover; }
   ```

## Editing Content

All text lives directly in `index.html` — no CMS or data file, so just
search for the section (Hero, Selected Projects, About, Education & Skills,
Certifications, Experience, Contact) and edit the text in place.

## Notes

- Fonts (Big Shoulders Display, Inter, Caveat) load from Google Fonts via
  `<link>` tags in the `<head>` — an internet connection is needed the first
  time a browser loads the page (fonts are then cached).
- The site is fully responsive from 320px mobile up through desktop.
- `prefers-reduced-motion` is respected — scroll-reveal animations are
  skipped for users who have that OS setting enabled.
- No frameworks, no build step, no dependencies — easy to host anywhere
  that serves static files.
