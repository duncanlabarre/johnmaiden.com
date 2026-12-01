# johnmaiden.com — static site

Plain HTML/CSS. No build step, no WordPress, no PHP.

```
index.html            Home
gallery/index.html    /gallery/
video/index.html      /video/
contact/index.html    /contact/
404.html              GitHub Pages "not found" page
css/base.css          All styles
images/               Logo, photos, band/brand logos, favicons
.nojekyll             Tells GitHub Pages to serve files as-is
```

Pages use relative links, so they work from a custom domain, a
`username.github.io/repo/` URL, or opened locally. (Only `404.html` uses
root paths, so it looks right on the custom domain.)

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy with GitHub Pages

1. Push the contents of this folder to the root of a GitHub repo.
2. Repo **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
3. For the custom domain, enter `johnmaiden.com` under **Custom domain** (GitHub adds a `CNAME` file),
   then point the domain's DNS at GitHub Pages and tick **Enforce HTTPS**.
