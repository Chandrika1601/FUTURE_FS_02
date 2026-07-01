# Amber & Ash — Café Website

A single-page, mobile-friendly website built for a local café/restaurant, in an elegant black-and-gold design. Built with plain HTML, CSS, and JavaScript — no build tools or frameworks required.

**Live preview:** open `index.html` directly in any browser, or deploy it in under a minute (instructions below).

---

## What's included

- **Home / Hero** — introduces the business with a headline, tagline, and clear calls to action
- **About** — the story, values, and quick trust stats
- **Menu** — tabbed categories (Coffee, Breakfast, Mains, Desserts) with prices
- **Gallery** — photo grid of the space, food, and drinks
- **Testimonials** — customer reviews
- **Contact** — working-ready contact form, WhatsApp button, click-to-call button, Google Maps embed
- Fully responsive (mobile, tablet, desktop), fast-loading (no heavy libraries), accessible focus states, and reduced-motion support

---

## How to make this YOUR real business

Every placeholder is marked with a 🔧 emoji comment in `index.html`. Search for 🔧 and replace:

1. **Business name** — replace "Amber & Ash" everywhere (nav, hero, footer)
2. **Address, phone number, hours** — in the Contact section `info-card`
3. **Menu items & prices** — swap in the real menu/services
4. **Photos** — replace the Unsplash placeholder image URLs with real photos of the business (interior, food, products). You can host images free on the same GitHub repo (`/images` folder) or use a free image host.
5. **Google Maps embed** — replace the address in the iframe `src` query with the real business address
6. **WhatsApp number** — replace `919876543210` in both the floating button and the Contact section (format: country code + number, no spaces or `+`)
7. **Contact form** — sign up free at [formspree.io](https://formspree.io), create a form, and paste your form ID in place of `YOUR_FORM_ID` in the `<form action="...">` tag. This lets the contact form actually email you when someone submits it — no backend needed.
8. **Testimonials** — replace with real customer quotes (ask happy regulars, or use Google Reviews with permission)
9. **Footer credit** — add your name as the site's builder

---

## How to publish it live (free options)

**Option A — GitHub Pages (recommended, free, easy to hand off)**
1. Create a new GitHub repository and upload `index.html`
2. Go to Settings → Pages → set source to the `main` branch, root folder
3. Your site goes live at `https://yourusername.github.io/repo-name/`

**Option B — Netlify Drop**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the folder containing `index.html`
3. Get an instant live link, no account required for a quick preview

**Option C — Vercel**
1. Import the GitHub repo at [vercel.com](https://vercel.com)
2. Deploy — done in about a minute

---

## Tech notes

- Fonts: Fraunces (display serif) + Jost (body) + Space Mono (labels/prices), loaded from Google Fonts
- No frameworks, no build step — just open `index.html`
- The thin gold vertical line on the left (desktop only) fills as you scroll, echoing coffee being poured — the site's one signature visual detail
- Contact form uses [Formspree](https://formspree.io) (free tier) so it works on a static site with no server
