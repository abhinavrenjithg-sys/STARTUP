# Nameplate website

Live: https://abhinavrenjithg-sys.github.io/STARTUP/ (GitHub Pages, deploys on every push to `main`).

## Settings (top of the main script in `index.html`, search for `const SITE=`)
- `db` – Supabase project that stores form enquiries in the `nameplate_leads` table. The key is a public publishable key; the table only allows inserting, never reading, from the website.
- `contact` – WhatsApp, phone and email shown in the footer and used if saving fails.
- `ga` – Google Analytics 4 id (`G-…`). When set, a cookie banner appears and analytics loads only after the visitor accepts.

## Reading enquiries
Supabase dashboard → Table Editor → `nameplate_leads`. Change `status` as you work (`new`, `called`, `trial`, `client`, `closed`).

## Moving to your own domain
1. Repo Settings → Pages → Custom domain.
2. Replace `https://abhinavrenjithg-sys.github.io/STARTUP/` with your domain in `index.html`, `privacy.html`, `terms.html`, `sitemap.xml`, `robots.txt`, and change `<base href="/STARTUP/">` in `404.html` to `/`.
