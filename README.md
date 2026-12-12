# Portfolio

Personal portfolio for **Sai Subhashree**, a BTech Computer Science student at KIIT. A static, hand-coded site with a live cipher playground and a project case study.

**Live:** https://saisubhashree.github.io/portfolio/

## Tech

- Plain HTML, CSS, and JavaScript
- No frameworks, package manager, or build step
- Deployed with GitHub Pages from the `main` branch

## Pages

| Page | What it is |
|---|---|
| [index.html](index.html) | Homepage: intro, Now, projects, cipher playground, education, skills, activities, contact |
| [cryptography.html](cryptography.html) | Case study: six classical ciphers and the math behind them |
| [404.html](404.html) | Custom not-found page, served automatically by GitHub Pages |

## Files

| File | Purpose |
|---|---|
| [styles.css](styles.css) | Shared styles, light/dark theme, responsive layout |
| [favicon.svg](favicon.svg) | Browser-tab icon |
| [apple-touch-icon.png](apple-touch-icon.png) | iOS home-screen icon |
| [og.png](og.png) | 1200×630 social preview image |
| [resume.pdf](resume.pdf) | Downloadable resume |
| [sitemap.xml](sitemap.xml) | Page list for search engines |
| [robots.txt](robots.txt) | Crawler rules and sitemap pointer |

Keep the same filenames when replacing images or the resume.

## Preview locally

From the repo root:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

A local server is recommended for `404.html`, since it uses absolute paths.

## Editing content

- **Homepage:** edit `index.html`. The "Now" section is near the top; keep the date current.
- **Case study:** edit `cryptography.html`.
- **Projects:** copy the commented project block in `index.html` and fill in the title, description, tags, and links.
- **Colors/theme:** edit the CSS variables in `:root` and the dark-mode block at the top of `styles.css`.
- **Cipher demo:** the JavaScript is inline at the bottom of `index.html`. It supports Caesar and Vigenère, encrypt/decrypt, copy, and reverse.
- **Resume:** replace `resume.pdf` with a new file, keeping the same name.
- **Social card:** replace `og.png` with a 1200×630 image.

## Deployment

Push to `main`:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

GitHub Pages rebuilds automatically. The site is served from the repo root.

## Notes

- The site uses the GitHub Pages project URL, `saisubhashree.github.io/portfolio/`; the old `saisubhashree.com` custom domain is no longer configured.
- If you restore a custom domain, update the canonical, Open Graph, and Twitter URLs in both HTML files, plus `sitemap.xml`, `robots.txt`, and the asset/home links in `404.html`.
- On a project Pages site, `robots.txt` is not read from the domain root; the sitemap is linked from each page instead.
