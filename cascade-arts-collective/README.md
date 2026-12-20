# Cascade Arts Collective

Static rebuild of cascadeartscollective.carrd.co, ready for GitHub Pages.

## Files

- `index.html` – the page
- `style.css` – all styles
- `images/dots.svg` – the animated dot pattern behind "Celebrate Community Together"
- `images/favicon.svg` – browser tab icon
- `images/` – photos and the share preview image
- `.nojekyll` – tells GitHub Pages to serve files as-is

## Put it on GitHub Pages

1. Create a new repo on GitHub (for example `cascade-arts-collective`).
2. Upload everything in this folder to the root of the repo, including the hidden `.nojekyll` file.
3. In the repo, go to **Settings > Pages**, set Source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site will be live at `https://<your-username>.github.io/cascade-arts-collective/` within a minute or two.

## Custom domain (optional)

When the site moves to its own domain, update the four `localfocusdigital.github.io/demos/cascade-arts-collective/` addresses at the top of `index.html` (canonical, og:url, og:image, and the JSON-LD url) to the new address.

To serve it at `cascadeartscollective.com`:

1. In **Settings > Pages**, enter the domain under Custom domain. GitHub adds a `CNAME` file to the repo.
2. At your domain registrar, add four `A` records for the apex domain pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`, plus a `CNAME` record for `www` pointing to `<your-username>.github.io`.
3. Once DNS resolves, tick **Enforce HTTPS**.

If the email address `hello@cascadeartscollective.com` runs on that domain, leave the existing MX records alone when you change DNS.
