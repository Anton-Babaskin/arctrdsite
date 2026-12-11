<p align="center">
  <img src="docs/cover.webp" alt="ARC Trading website on desktop and mobile" width="100%">
</p>

<h1 align="center">ARC Trading — corporate website</h1>

<p align="center">
  <b>A bilingual website for an international metals group, from iron ore to finished steel.</b><br>
  Istanbul · Turkish / English · 25 product lines · desktop and mobile
</p>

<p align="center">
  <a href="https://arc-trading.com"><b>arc-trading.com</b></a> &nbsp;·&nbsp; <b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a>
</p>

---

## The client

**Arc Trading İç ve Dış Ticaret Limited Şirketi** is an Istanbul-based metals and chemicals trading company: a strategic partner of mining and metallurgical enterprises worldwide, handling sourcing, trade support and logistics for construction, shipbuilding and steelmaking buyers in Europe, the Middle East, Africa and Asia.

| 600 000 t | 20 000 | 4.7 Mt/y | 5.0 Mt/y | 3.9 Mt/y | 25 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| delivered in 2023 | people in the partner network | pig iron capacity | steel capacity | coke capacity | product lines |

The range runs the whole chain: iron ore fines, limestone and slag; pig iron, slabs and billets; rebar, wire rod, plate, beams and angles; ferroalloys; coal chemicals; industrial gases.

## The job

The old site carried real data but hid it: monthly volumes, applications and specification tables for every product were **screenshots** (`bl1.png` … `bl48.png`), unreadable on a phone. There was no mobile layout and no clear way from a product to an enquiry.

The new site:

- **One design system** for 8 page types and 2 languages: Turkish by default, English in `en/`; the language switch opens the same page in the other language.
- **25 product pages built from data.** Every table from the old screenshots was transcribed into real markup: sizes, steel grades, GOST and TU standards, monthly volumes, applications. Each product links to its group, to the previous and next position and to the contacts.
- **Mobile first.** The home catalogue turns into a swipeable rail, filters swipe in one row, the menu opens full screen.
- **Old links still work.** `/tr/` and every `/service/#u1` … `#u25` anchor of the old catalogue lead to the right new page.

## Motion

<p align="center">
  <img src="docs/tour.webp" alt="Home page: splash, hero slider, scroll animations" width="100%">
</p>

- **Splash** with the logo, once per browser session and only on the entry page; inner pages open instantly.
- **Hero slider**: four slides, a slow Ken Burns pan, crossfades, dots with a progress ring and a `01 / 04` counter. It pauses on hover and works with the keyboard arrows and with a swipe.
- **Headline** that assembles letter by letter, without ever breaking a word.
- **Running line** with all 25 products.
- **Scroll reveal** with a stagger, **parallax** behind photography, figures that **count up** when they come into view.
- **Advantages as a timeline**: the rail draws itself as you scroll and each numeral turns gold.
- **3D tilt** on product cards, **magnetic** buttons and a custom cursor, only where there is a real mouse.
- **Catalogue filters** that rearrange the grid with a FLIP animation.
- Smooth scrolling (Lenis + GSAP ScrollTrigger), reading progress bar, back-to-top button, contacts copied to the clipboard with one click.
- A Google map that does not catch the scroll on phones: it wakes up on tap.
- An **outline wordmark** across the whole footer.
- `prefers-reduced-motion` turns all of it off.

## Design

<p align="center">
  <img src="docs/design.webp" alt="Palette, typography and components" width="100%">
</p>

- **Industrial weight, calm surfaces.** White and light grey canvas, large industrial photography under a soft white scrim, so the text always stays readable.
- **One accent, taken from the logo.** Amber `#FFC82C` for fills, buttons and slider dots; the darker `#E5A900` for thin lines and icons on white, where the bright tone disappears. Graphite `#11101F`, the background of the logo file, carries the header, footer and primary actions, so the logo sits in the header without a plate.
- **Typography.** Inter Tight 800 for headlines with tight tracking; Inter for text at 17 px with 1.7 line height.
- **Honest hover.** All hover effects live in one `@media (hover:hover) and (pointer:fine)` block. On touch screens they would stick after a tap, so phones get short press feedback instead.

## Mobile

<p align="center">
  <img src="docs/phones.webp" alt="The site on a phone" width="100%">
</p>

## Pages

| | |
|:---:|:---:|
| <img src="docs/screens/advantages.webp" alt="Key advantages"><br><sub>Key advantages: scroll-drawn timeline</sub> | <img src="docs/screens/catalogue.webp" alt="Catalogue"><br><sub>Catalogue with filters</sub> |
| <img src="docs/screens/product.webp" alt="Product page"><br><sub>Product page: volume, specification, actions</sub> | <img src="docs/screens/industries.webp" alt="Industries"><br><sub>Industries the material goes to</sub> |
| <img src="docs/screens/contact.webp" alt="Contacts"><br><sub>Contacts with a live map</sub> | <img src="docs/screens/home-tr.webp" alt="Turkish version"><br><sub>Turkish version, the default</sub> |

## Engineering

- **No build, no framework.** Plain HTML, one stylesheet (~45 KB) and one script (~58 KB), unminified. It opens from any static host as is.
- **One script for both languages.** A page declares its language and base path (`<html lang="tr">`, `<html lang="en" data-base="../">`); the script picks the dictionary and the asset paths from them.
- **Data, not markup, for products.** Names, groups, descriptions, volumes and specification tables live in `assets/site.js`; product pages and the catalogue are rendered from them.
- **Secure by default.** A Content Security Policy on every page, Subresource Integrity on the CDN scripts, no forms, no analytics, no cookies.
- **Clean publishing.** A GitHub Actions workflow publishes only the site's own files; nothing else from the repository reaches the domain.

<details>
<summary><b>For developers</b>: structure, local run, editing, publishing, security</summary>

### Structure

| Path | What is inside |
|---|---|
| `index.html` | Home page: hero slider, about, featured products, advantages, contacts |
| `products.html` | Full catalogue with a group filter |
| `product.html` | Product page, rendered from `?id=uN` |
| `about.html`, `industries.html`, `logistics.html`, `quality.html` | Company, sectors, delivery, quality and standards |
| `contact.html` | Contacts and map |
| `404.html` | "Page not found" |
| `en/` | The same pages in English |
| `tr/`, `service/` | Redirects that keep the old site's links working |
| `assets/site.css` | All styles |
| `assets/site.js` | Behaviour and catalogue data |
| `img/` | Images |
| `docs/` | Screenshots for this README (not published) |
| `.github/workflows/pages.yml` | Publishing to GitHub Pages |

### Run locally

```bash
python3 -m http.server 8099
```

Open http://localhost:8099. All links are relative, so the site works both at a domain root and in a sub-folder.

### Editing

- **Products**: `PRODUCTS` (name, id, group), `FEATURED` (six on the home page), `INFO` / `INFO_TR` (descriptions), `SPEC` and `VOL` (specification and volume) in `assets/site.js`. The picture is `img/<id>.jpg`.
- **Interface text**: the `UI` object in `assets/site.js`, one set per language with the same keys.
- **Page text**: directly in the HTML; change the Turkish page and its copy in `en/` together.
- **Cache**: after changing `site.css` or `site.js`, raise the `?v=` number in every page.

### Publishing

The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`. It ships **only the site files**: the HTML pages, `en/`, `tr/`, `service/`, `assets/`, `img/`. README, `docs/`, `.github/` and any other repository files never reach the public site. One-time setting: **Settings → Pages → Source: GitHub Actions**.

### Security

- Every page carries a **Content Security Policy** (`<meta http-equiv="Content-Security-Policy">`). When adding an external service, add its domain to the policy on **every** page.
- External libraries are pinned to an exact version and checked with **Subresource Integrity**. After changing a library version, compute the new hash:

  ```bash
  curl -s URL | openssl dgst -sha384 -binary | openssl base64 -A
  ```
- The site has no forms: visitors write by e-mail or call. The CSP forbids forms (`form-action 'none'`).
- Images go into the repository without metadata (camera, GPS, author, software).
- No passwords, keys or personal notes in the repository: `.gitignore` blocks the common cases.
- How to report a vulnerability: [SECURITY.md](SECURITY.md).

### Third-party components

| Component | Used for | License |
|---|---|---|
| [GSAP 3.12.5](https://gsap.com/) + ScrollTrigger | Scroll animations (cdnjs) | GreenSock standard license |
| [Lenis 1.1.18](https://github.com/darkroomengineering/lenis) | Smooth scrolling (jsDelivr) | MIT |
| [Inter, Inter Tight](https://fonts.google.com/) | Fonts (Google Fonts) | SIL OFL 1.1 |
| Google Maps embed | Office map on the contact page | Google Maps terms |

</details>

## Credits

Design and development: **[Anton Babaskin](https://github.com/Anton-Babaskin)**, 2026.

## Rights

Design and code © Anton Babaskin. The ARC Trading name, logo and texts belong to Arc Trading İç ve Dış Ticaret Limited Şirketi; photographs belong to their owners.
No open-source license is granted: the code and content may not be reused without written permission.
