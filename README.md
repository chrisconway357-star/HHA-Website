# Hay Hill Advisors — Production Website

## Project Structure

```
hayhill/
├── index.html          ← Home page
├── about.html          ← About page
├── services.html       ← Services (5 phases)
├── people.html         ← Team bios
├── publications.html   ← Publications & Events
├── contact.html        ← Contact form + sidebar
├── css/
│   └── style.css       ← All styles (shared)
├── js/
│   └── main.js         ← Header, mobile menu, scroll animations, form
└── img/                ← Add your hero images here (see below)
```

## Quick Start (Local Preview)

Just open `index.html` in your browser. Everything works locally — no build step needed.

For a local dev server (optional, for hot-reloading):
```bash
npx serve .
```

---

## Deploying to Production

### Option 1: Netlify (Recommended — Free)
1. Go to [netlify.com](https://netlify.com) and sign up
2. Drag & drop the entire `hayhill/` folder onto the Netlify dashboard
3. Done. You'll get a URL like `random-name.netlify.app`
4. To use your domain: Settings → Domain Management → Add custom domain → `www.hayhilladvisors.com`
5. Netlify handles HTTPS automatically

### Option 2: Vercel (Free)
1. Go to [vercel.com](https://vercel.com) and sign up
2. Install Vercel CLI: `npm i -g vercel`
3. In the project folder, run: `vercel`
4. Follow the prompts → deployed
5. Add custom domain in Vercel dashboard

### Option 3: GitHub Pages (Free)
1. Create a GitHub repo (e.g., `hayhilladvisors-site`)
2. Push this folder to the repo
3. Settings → Pages → Source: Deploy from branch → `main` → `/ (root)`
4. Add custom domain in GitHub Pages settings

---

## Making the Contact Form Live

The form currently runs in demo mode (shows a success message without sending).

### To connect it with Formspree (easiest):
1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form → you'll get an endpoint like `https://formspree.io/f/xyzabc`
3. In `contact.html`, find this line:
   ```html
   <form id="contact-form" action="#" method="POST">
   ```
4. Replace `#` with your Formspree URL:
   ```html
   <form id="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
5. That's it — submissions will go to your email

### If deploying on Netlify:
Netlify has built-in form handling. Just add `netlify` to the form tag:
```html
<form id="contact-form" action="/thank-you" method="POST" data-netlify="true">
```

---

## Adding Hero Images

Place your hero images in the `img/` folder with these filenames:
- `hero-home.jpg` — Foggy hills, golden hour, or warm architectural detail
- `hero-about.jpg` — Warm architectural interior, sunlit reading room
- `hero-services.jpg` — Abstract gold/maroon geometric or marble close-up
- `hero-people.jpg` — Subtle texture or plain dark background
- `hero-publications.jpg` — Atmospheric landscape or styled book photo
- `hero-contact.jpg` — Minimal architectural detail or color block

**Image tips:**
- Aim for 1920×1080px or larger
- Keep them warm and muted — avoid saturated colors
- The CSS overlay handles the color treatment automatically
- Compress with [squoosh.app](https://squoosh.app) to keep file sizes under 200KB

**Without images:** The site still works perfectly — the gradient overlays provide the full visual treatment on their own.

---

## Adding Your Logo Images

To use logo image files instead of the text logo:
1. Place your logos in `img/`:
   - `logo-header.png` (for the header — ~36px tall)
   - `logo-footer.png` (for the footer — lighter version)
2. In each HTML file, replace the text logo:
   ```html
   <!-- Replace this: -->
   <span class="logo-text">Hay Hill <span class="gold">Advisors</span></span>
   
   <!-- With this: -->
   <img src="img/logo-header.png" alt="Hay Hill Advisors" class="logo-img">
   ```

---

## What's Included

- ✅ 6 fully designed pages matching your mockup
- ✅ Responsive design (mobile hamburger menu, stacking layouts)
- ✅ Scroll-triggered fade-in animations
- ✅ Sticky header with scroll shadow
- ✅ Working contact form (Formspree-ready)
- ✅ SEO meta tags and Open Graph tags
- ✅ SVG favicon
- ✅ Accessible navigation (keyboard, screen reader)
- ✅ Print styles
- ✅ Zero dependencies — pure HTML/CSS/JS

## What to Customize

- [ ] Replace placeholder hero images
- [ ] Replace "John Doe" bio with real content
- [ ] Add your Formspree/Netlify form endpoint
- [ ] Update LinkedIn URL (currently links to linkedin.com)
- [ ] Add logo image files when ready
- [ ] Add headshot photo when available
- [ ] Review and update disclaimer text in footer
