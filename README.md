# Next Stop Barber Shop

Website for **Next Stop Barber Shop** — a traditional barbershop in Sayre, Pennsylvania
specializing in men's haircuts.

- **Address:** 243½ Desmond Street, Sayre, PA 18840
- **Phone:** (607) 857-2349
- **Hours:** Mon 8–1 · Tue–Fri 8–6 · Sat 8–12 · Sun closed
- **Price:** $16 per haircut · walk-in or by appointment
- **Facebook:** https://www.facebook.com/nextstopbarbershop

## About this site

A single-page, fully static website — just `index.html` plus the `images/` folder.
No build step and no dependencies; it runs in any browser and on any static host.

```
.
├── index.html        # the whole site (HTML + CSS + a little JS)
└── images/
    ├── logo.jpg          # the train-badge logo
    ├── storefront.jpg    # hero photo (the shop front)
    └── barber-client.jpg # "the shop" / about photo
```

## View it locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Drag-and-drop the folder onto a free static host like
[Netlify Drop](https://app.netlify.com/drop) or
[GitHub Pages](https://pages.github.com/) (Settings → Pages → deploy from `main`).
