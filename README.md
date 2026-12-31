# Le Quang Huy — Portfolio

Personal portfolio of **Le Quang Huy**, Multimedia Communication graduate (FPT University HCMC, 2022–2026).

A single-page static site, available in **English and Vietnamese** (EN / VI toggle, or add `?lang=vi` to the URL).

## Structure

```
index.html   — the whole site (HTML, CSS and JavaScript in one file)
img/         — photos, logos, backgrounds and decorative textures
media/       — project galleries (images and MP4 videos)
```

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Any static host works (Vercel, Netlify, GitHub Pages): publish the repository root as-is.
