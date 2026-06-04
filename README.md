# wbadr.com

Personal website for Waleed Badr — Software Engineer. A single static page,
no build step, no dependencies. Just open `index.html`.

## Structure

```
.
├── index.html          # all content (semantic HTML)
├── assets/
│   ├── css/styles.css  # styles + light/dark theme (CSS variables)
│   └── js/main.js      # theme toggle, scroll reveal, email assembly
├── favicon.svg
├── CNAME               # custom domain for GitHub Pages
├── robots.txt
└── sitemap.xml
```

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Editing content

Everything is in `index.html`. To add a job, copy a `.timeline__item`
block; to add a project, copy a `.card`. Colors and spacing live as CSS
variables at the top of `assets/css/styles.css`.

The contact email is assembled in `assets/js/main.js` (`user` + `domain`)
to avoid naive scrapers — change it there if you want a different address.

## Deploy

### GitHub Pages (the `CNAME` file is already set for `wbadr.com`)
1. Create a repo and push these files to the `main` branch.
2. Settings → Pages → Source: `main` / root.
3. Settings → Pages → Custom domain: `wbadr.com` (already in `CNAME`).
4. At your DNS provider, point the domain at GitHub Pages:
   - Apex `wbadr.com`: four A records → `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153` (and AAAA records if you want IPv6).
   - `www`: CNAME → `<your-username>.github.io`.
5. Enable "Enforce HTTPS" once the cert is issued.

### Netlify / Vercel / Cloudflare Pages
Drag-and-drop the folder (or connect the repo). No build command, publish
directory = project root. Add `wbadr.com` as a custom domain in the dashboard
and follow its DNS instructions. (Remove `CNAME` if not using GitHub Pages.)
```
