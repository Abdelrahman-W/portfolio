# Abdelrahman Waleed — Portfolio

A bilingual (English / Arabic) one-page portfolio for **Abdelrahman Waleed** — WordPress & plugin developer based in Suez, Egypt.

Live: **https://abdelrahman-w.github.io/portfolio/**

## What's inside

- `index.html` — markup, CSS, and JavaScript in one page. No build step, no dependencies, no tracking.
- `assets/` — screenshots of live client projects and the CV PDF.
- Instant **EN ⇄ AR** switching with full RTL layout, driven by an in-page `I18N` dictionary.
- **Dark / light** themes; both preferences persist in `localStorage`.
- A 3D coverflow hero stage, an interactive capabilities terminal, and pointer-driven 3D tilt on project media.
- A subtle ambient particle canvas and scroll reveals, all respecting `prefers-reduced-motion`.
- Fonts from Google Fonts: Inter for Latin text, IBM Plex Sans Arabic for Arabic, JetBrains Mono for technical labels.

## Sections

Hero (3D coverflow of live projects) · Selected work · Capabilities · Process · Background & experience · Contact

## Projects shown

- **Eg App** — agency site and bilingual digital-product store (WooCommerce).
- **Nagafa Store** — service business and Arabic content hub for chandelier cleaning, installation and maintenance.
- **Farha** — multi-vendor wedding marketplace (Dokan).
- **Tamayoz** — learning platform for Gulf curricula (LearnPress).
- **Screen EG** — digital signage and commercial hardware catalogue.

## Editing

Everything lives in `index.html`. Copy is addressed by `data-i18n` / `data-i18n-html` keys — update the `I18N` object (both `en` and `ar`) to change text in either language. The capabilities panel is driven by the `CAPS` array next to it. A key that exists in only one language silently keeps the original markup.

## Contact

- Email: abdelrahman959@gmail.com
- WhatsApp: +20 127 475 7241
- Location: Suez, Egypt — open to remote
