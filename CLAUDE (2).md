# Rain Design mStand: one-page product site

A single page that advertises the Rain Design mStand laptop stand (Week 1 workshop).
Published with GitHub Pages from `main`, `/ (root)`.

## Files
- `index.html`: the whole site (HTML, CSS, embedded product photo). No build step, no JavaScript libraries.

## Page structure
Sticky navbar with smooth scroll (a short script in `index.html`, about 0.7 s), then these sections in this order:
Image, Details, Pros, Cons, Review, Buy, Contact. Contact is always last.

## Design
- Colours: navy `#1f3a5f` (navbar), orange `#c25a20` (headings), light orange `#ffc59e` (hover), background `#faf8f5`, text `#1d2733`, divider `#e4ddd3`
- Font: system-ui. Content width: 900px max. Gradient hero, alternating section backgrounds, rounded cards, spec tiles.
- Extra colours: `#35608f` (hero gradient), `#2e7d4f` (pros), `#b23b3b` (cons), `#a8481a` (links), `#dbe8f6` and `#c5d6ea` (hero text)
- The navbar wraps to two rows on narrow screens, so every link stays visible.
- Do not add new colours without a reason.

## Research notes
- Material: anodized aluminum (Adorama)
- Height 150 mm, width 253 mm, list price US$49.90, 2-inch cable hole (Rain Design)
- Weight 2.89 lb, about 1.3 kg (Best Buy)
- Price in Thailand: not checked

Sources:
- https://www.raindesigninc.com/products/mstand
- https://www.adorama.com/RDNMSSGY.html
- https://www.bestbuy.com/product/rain-design-mstand-laptop-stand-space-gray/J34C76FJ3Y

## Rules
1. Never invent data, prices, reviews or contact details. Write `TODO: verify` instead.
2. The Review section is a summary of published information, not a hands-on test. Keep that label unless the author has used the product.
3. Keep the product photo credit accurate.
4. Never commit keys or other secrets.
5. Plan first, change one thing at a time, then check the page in a browser.
