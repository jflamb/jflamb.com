# jflamb.com

Static placeholder for Jaime Lamb's personal domain.

## Local preview

```sh
python3 -m http.server 4173
```

Open <http://localhost:4173>.

## Hosting

The site is published from the `main` branch with GitHub Pages. The custom domain is declared in `CNAME`; DNS is managed in DNSimple.

## Design

The page is built on [Ledger](https://github.com/jflamb/ledger), the shared design system for the jflamb.com sites. `ledger.css` is vendored — refresh it with `npm run sync:site -- /path/to/jflamb.com` from the ledger repo (`npm run check:drift` there verifies the copy). `styles.css` holds only site-local layout and decoration, consuming Ledger's semantic tokens.

The page uses semantic HTML, responsive CSS, system fonts, and no runtime dependencies. The only JavaScript is a small inline theme bootstrap that honors the `jflamb-theme` preference cookie shared across *.jflamb.com (falling back to localStorage, then the system preference). Light, dark, high-contrast, and print themes come from Ledger. The original visual reference is stored at [`docs/design-concept.png`](docs/design-concept.png).
