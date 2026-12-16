# 🥐 Sunrise Bakery

Family bakery in Jaipur’s C-Scheme baking fresh bread, eggless cakes & cookies daily. Order custom cakes on WhatsApp.

**Live site:** https://ajendras.github.io/sunrise-bakery/

## What's on the site

- `/` — Sunrise Bakery
- `/menu.html` — Menu & Prices
- `/cakes.html` — Custom Cakes
- `/about.html` — Our Story
- `/faq.html` — FAQ
- `/contact.html` — Contact & Visit
- `/404.html` — Page Not Found preview

## Project structure

Paths are relative to the site root (`/sunrise-bakery/` on GitHub Pages).

| URL path | Source file |
| --- | --- |
| `/` | [index.html](index.html) |
| `/menu.html` | [menu.html](menu.html) |
| `/cakes.html` | [cakes.html](cakes.html) |
| `/about.html` | [about.html](about.html) |
| `/faq.html` | [faq.html](faq.html) |
| `/contact.html` | [contact.html](contact.html) |
| `/404.html` (preview) | [404.html](404.html) |

- [manifest.json](manifest.json): Web app name, start URL, colors, and icons.
- [sitemap.xml](sitemap.xml): Public page URLs for search engines.
- [robots.txt](robots.txt): Crawler instructions and a link to the sitemap.
- [.nojekyll](.nojekyll): Tells GitHub Pages to serve the files without Jekyll processing.
- [.github/](.github/): GitHub issue and pull request templates.

Each page keeps its CSS and JavaScript inline in its HTML file. For shared
navigation or footer changes, check the other pages for the same markup.

## Features

- 🌾 **Fresh Daily** — Bread, cookies and cakes baked fresh every single morning in our Jaipur kitchen.
- 🥚 **100% Eggless** — All cakes and many cookies are completely egg-free to suit dietary needs.
- 🎂 **Custom Cakes** — Personalised designs and flavours for birthdays, anniversaries and events.
- 📍 **C-Scheme Location** — Easy to find in central Jaipur with ample parking and pickup options.
- 💬 **WhatsApp Orders** — Instant custom-cake quotes and ordering via our dedicated number.
- 📋 **Clear Pricing** — Transparent menu with weights and prices so you know exactly what you pay.
- 🕒 **Long Hours** — Open daily 8:00–21:00 so you can pick up fresh bread on your way home.

## Edit and run

Built with **Plain HTML, CSS & JavaScript (no build, fastest)**.

Open `index.html` in a browser, or run a local server:

```bash
python -m http.server 8000
```

Every push to `main` publishes the site automatically with GitHub Pages.

## Next steps before launch

- Replace the demo photography (picsum.photos) with your own high-resolution bakery, product and cake images kept in an `/images/` folder.
- Check all contact details, opening hours and prices are accurate.
