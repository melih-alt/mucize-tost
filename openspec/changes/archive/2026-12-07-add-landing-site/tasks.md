# Tasks

## 1. Site content and markup

- [x] 1.1 Create `index.html` (lang=tr) with hero, `#menu`, delivery area, hours, payment, contact sections; verify all six neighbourhoods, phone and hours appear via `grep`
- [x] 1.2 Add `style.css`, mobile-first; verify call button is visible in the first screen at 390px width via screenshot
- [x] 1.3 Add title, meta description, canonical, Open Graph tags; verify they contain "Odunpazarı" and "Eskişehir"
- [x] 1.4 Add JSON-LD `Restaurant` block; verify it parses with `python3 -m json.tool` and matches the spec scenario

## 2. Quality gates

- [x] 2.1 Run Lighthouse mobile on the local page; verify Performance, Accessibility, SEO are each ≥ 90
- [x] 2.2 Add `robots.txt` and `sitemap.xml` after the URL is known; verify they are served

## 3. Publish and link

- [x] 3.1 Publish to a free host (GitHub Pages preferred); verify the public URL returns 200 and renders
- [x] 3.2 Run Lighthouse on the public URL; verify scores still ≥ 90
- [x] 3.3 Put the URL into the Business Profile Website field and `URL#menu` into the menu-link field; verify they appear as pending/saved in the editor
