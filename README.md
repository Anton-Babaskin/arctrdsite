# ARC Trading — website

**English** · [Русский](README.ru.md)

Corporate website of **Arc Trading İç ve Dış Ticaret Limited Şirketi**, a metals and chemicals trading company in Istanbul.

Live site: **https://arc-trading.com**

- Static site: HTML, CSS and plain JavaScript. No build step, no server code, no database.
- Two languages: **Turkish** (default, site root) and **English** (`en/`). The EN/TR switch opens the same page in the other language.
- Catalogue of 25 positions; every position has its own page, built from the data in `assets/site.js`.

## Structure

| Path | What is inside |
|---|---|
| `index.html` | Home page: hero slider, about, featured products, advantages, contacts |
| `products.html` | Full catalogue with a group filter |
| `product.html` | Product page, rendered from `?id=uN` |
| `about.html`, `industries.html`, `logistics.html`, `quality.html` | Company, sectors, delivery, quality and standards |
| `contact.html` | Contacts, enquiry form, map |
| `404.html` | "Page not found" |
| `en/` | The same pages in English |
| `tr/`, `service/` | Redirects that keep the old site's links working |
| `assets/site.css` | All styles |
| `assets/site.js` | Behaviour and catalogue data |
| `img/` | Images |
| `.github/workflows/pages.yml` | Publishing to GitHub Pages |

## Run locally

```bash
python3 -m http.server 8099
```

Open http://localhost:8099. All links are relative, so the site works both at a domain root and in a sub-folder.

## Editing

- **Products** — `PRODUCTS` (name, id, group), `FEATURED` (six on the home page), `INFO` / `INFO_TR` (descriptions), `SPEC` and `VOL` (specification and volume) in `assets/site.js`. The picture is `img/<id>.jpg`.
- **Interface text** — the `UI` object in `assets/site.js`, one set per language with the same keys.
- **Page text** — directly in the HTML; change the Turkish page and its copy in `en/` together.
- **Cache** — after changing `site.css` or `site.js`, raise the `?v=` number in every page.

## Publishing

The site is published to GitHub Pages by the workflow in `.github/workflows/pages.yml` on every push to `main`.
The workflow publishes **only the site files**: the HTML pages, `en/`, `tr/`, `service/`, `assets/`, `img/`.
`README`, `.github/` and any other repository files never reach the public site.

One-time setting: **Settings → Pages → Source: GitHub Actions**. The custom domain `arc-trading.com` is set on the same page.

## Security

- Every page carries a **Content Security Policy** (`<meta http-equiv="Content-Security-Policy">`): scripts, styles, fonts and frames load only from the sources listed there. When adding an external service, add its domain to the policy on **every** page.
- External libraries are pinned to an exact version and checked with **Subresource Integrity** (`integrity="sha384-…"`): the browser refuses a file that was changed on the CDN. After changing a library version, compute the new hash:

  ```bash
  curl -s URL | openssl dgst -sha384 -binary | openssl base64 -A
  ```
- The contact form has no server behind it: it opens the visitor's mail app with a ready letter to the office address. Nothing is stored or sent to third parties.
- Images go into the repository without metadata (camera, GPS, author, software).
- No passwords, keys or personal notes in the repository: `.gitignore` blocks the common cases.
- How to report a vulnerability: [SECURITY.md](SECURITY.md).

## Third-party components

| Component | Used for | License |
|---|---|---|
| [GSAP 3.12.5](https://gsap.com/) + ScrollTrigger | Scroll animations (cdnjs) | GreenSock standard license |
| [Lenis 1.1.18](https://github.com/darkroomengineering/lenis) | Smooth scrolling (jsDelivr) | MIT |
| [Inter, Inter Tight](https://fonts.google.com/) | Fonts (Google Fonts) | SIL OFL 1.1 |
| Google Maps embed | Office map on the contact page | Google Maps terms |

## Rights

Texts, photos and logo © Arc Trading İç ve Dış Ticaret Limited Şirketi. All rights reserved.
No open-source license is granted: the code and content may not be reused without written permission.
