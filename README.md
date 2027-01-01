# LOTUS Website

Source of <https://lotus.nprod.net/>, built with [Hugo](https://github.com/gohugoio/hugo) and
[Hugo Blox](https://hugoblox.com).

## Layout

- `content/`: pages, posts, publications and people
- `config/_default/`: site settings, menus and Hugo modules
- `assets/media/`: images

## Development

Requires Hugo extended 0.169.0, Go (for the Hugo modules) and Node.js 26, as in
`.github/workflows/hugo-build.yml`.

```bash
npm install
npm run dev     # serve locally
npm run build   # write the site to public/
```

Files in `public/` and `docs/` from earlier builds are tracked, so `npm run build` changes tracked files. Do not commit
them: each push to `main` builds the site again and deploys it to GitHub Pages.
