# Ridge — Expedition Field-Guide Shopify Theme

**An Online Store 2.0 theme for outdoor, camping, hiking and adventure-gear stores that sell on the numbers.** Ridge dresses your catalog like a page torn from a printed field guide: light sand-and-stone surfaces, a single trail-marker rust accent, topographic contour motifs, and data-dense spec cards that read like a technical datasheet. If your products live or die on weight, capacity, temperature rating and packed size, Ridge puts those numbers front and centre.

**Who it's for:** gear brands, technical apparel, camping & hiking shops, sporting-goods retailers, and any merchant who wants an honest, utilitarian, trustworthy storefront instead of a moody dark "rugged-tech" look.

---

## Key features

### Outdoor / gear sections (the reason to buy Ridge)

- **Spec datasheet** — a ruled, field-manual readout of a product's hard specs (weight, capacity, temp rating, packed size, frame, hydration, hip belt…). Each spec is a block with a manual value, and can be wired to a product metafield so the numbers stay in sync per product. Includes a coordinate-style REF line, a materials list and a field-notes footer. Drop it on a product page (it reads that product's context) or use it standalone on the homepage.
- **Spec highlight** — pairs a flagship product image with the signature `.datasheet` spec table plus material chips, wrapped in corner registration ticks. Built to make one hero product feel measured and engineered.
- **Activity merchandising ("Shop by activity")** — use-case navigation tiles (Trail / Basecamp / Summit, or your own) that read like field-guide route cards, each with an icon, a terrain/difficulty datum line, an image and a link to a collection or URL.
- **Kit builder ("Complete the kit")** — a curated bundle shown as a packing-list datasheet. Required items are always added; optional items toggle on/off with a live subtotal, and the whole loadout is added to the cart in one tap. Each item posts as its own cart line so shoppers can adjust at checkout. Works even with JavaScript disabled.
- **Field test log** — a durability / materials storytelling panel: an image plus a stamped log of test entries (location, conditions, verdict) and headline durability stats, styled like a ranger's field notebook.
- **Field index ("dossier contents")** — a numbered, field-guide table of contents that ties the homepage chapters together with index numerals, coordinate datums and jump links. Purely structural, no merchant data required.
- **Trust bar** — compact icon + title + subtitle strip for shipping, guarantees, certifications and proof points.

### General storefront features

- **Online Store 2.0 architecture** — JSON templates with sections everywhere. Add, remove, reorder and configure sections on every page (home, product, collection, blog, article, pages, cart, search and more) directly in the theme editor — no code required.
- **Color schemes** — multiple editable schemes (sand/stone light and graphite dark out of the box) with full control over background, surface, border, text, heading, muted, accent and on-accent colors. Sections pick a scheme per-instance, so you can alternate light and dark bands down a page.
- **Typography with `font_picker`** — four independent font roles (heading, subheading, body, mono) using Shopify's native font library, so any font you choose is licensed and self-hosted by Shopify automatically. Defaults to a condensed expedition-signage heading with a technical mono datum face. No manual font files to manage.
- **Rich-media product gallery** — product galleries support images, native video, hosted video (YouTube / Vimeo) and 3D models, with image focal-point support so crops stay on-subject across devices.
- **Predictive search** — an instant search modal that suggests products, collections, pages and articles as the shopper types.
- **Mobile sticky add-to-cart** — a pinned add-to-cart bar on product pages with quantity stepper and live price, so the buy button is always one tap away on phones.
- **AJAX cart drawer** — add to cart without a page reload; the slide-out drawer updates instantly.
- **Accelerated checkout & Shop Pay** — dynamic checkout / payment buttons and Shop Pay Installments messaging where eligible.
- **Gift cards** — a polished gift-card template with a scannable QR code, plus a "send as a gift" recipient form (email, name, message and send date) on supported products.
- **Collection tools** — faceted filtering, sorting and pagination on collection and search pages.
- **Customer accounts** — full account area: login, register, account dashboard, order detail (with line discounts, subscription and unit-price support), addresses, activate-account and reset-password.
- **Accessibility** — semantic landmarks, visible focus states, accessible labels, skip links, keyboard-operable menus/drawers, and a "reduce animations" path. Built to pass Shopify's accessibility bar.
- **Performance** — lean, readable first-party JavaScript (well under Shopify's size budget), responsive `image_tag` with `srcset`/`sizes`, lazy loading and minimal blocking assets, so pages stay fast.
- **SEO & structured data** — JSON-LD structured data and clean meta tags out of the box.

---

## What's included

**Templates (every storefront page):**

- Home (`index`), Product, Collection, List collections, Cart, Search
- Blog, Article, Page, Page · About, Page · Contact
- Password, Gift card
- Customer: account, login, register, order, addresses, activate account, reset password

**Sections (~40+):** main sections for every template above, plus the content/merchandising library:

- Outdoor/gear: spec-datasheet, spec-highlight, activity-merchandising, kit-builder, field-test-log, field-index, trust-bar
- Content & social proof: slideshow, hero, editorial-split, rich-text, multicolumn, featured-products, product-recommendations, collection-list, reviews, logo-list, faq, custom-liquid
- Marketing: newsletter, newsletter-popup, subscribe-promo
- System: header (+ header group), footer (+ footer group), announcement, cart-drawer, main-404

**Snippets & assets:** product card (focal-point aware), cart line, variant/color swatches, search modal, icon set, fonts, meta tags, structured data, star ratings; `base.css` design system, readable `global.js` + `search.js`, and `qrcode.min.js` for gift-card QR.

**Localization:** a two-layer English locale (`en.default.json` for storefront strings + `en.default.schema.json` for every editor label), so the theme is fully translation-ready.

---

## Installation

1. Download the theme `.zip` you received with your purchase.
2. In your Shopify admin go to **Online Store › Themes**.
3. Click **Add theme › Upload zip file**, choose the Ridge `.zip`, and upload.
4. Once it appears in your theme library, click **Customize** to set it up, or **Actions › Publish** to make it live.

That's it — no app installation or external setup is required to use the core theme.

---

## Demo content & images

Ridge ships with demo copy, demo section settings and **placeholder imagery** so the theme looks complete the moment it's installed. Those demo images are placeholders for presentation only — **replace them with your own brand photography before launch.**

- A complete **image art-direction pack** is included with the theme as `prompts.txt`. It defines the Ridge look (palette, lighting, composition, the "one rust accent per frame" rule), lists every theme-asset image by exact filename and pixel size, and gives a product/collection photography style guide. Use it to brief a photographer or generate consistent, on-brand imagery, then drop the files into the matching slots.
- **Products and collections are your own.** The live demo store's catalog is seeded for presentation; in your store you add your real products and collections through the Shopify admin, then assign them to the featured-products, activity-merchandising and kit-builder sections.

---

## Customization

Everything below is editable from **Online Store › Themes › Customize** — no code.

**Theme settings (global):**

- **Colors** — edit each color scheme (background, surface, border, text, heading, muted, accent, on-accent). The rust accent drives buttons, links and highlights across the whole store.
- **Typography** — pick heading, subheading, body and mono fonts from Shopify's font library.
- **Layout** — set page width, upload your logo and favicon, and toggle scroll-reveal animations.

**Per-section settings:** every section has its own controls — headings, eyebrows, body copy, buttons/links, images, columns, color scheme, alignment, and section-specific options (e.g. spec rows and materials on the datasheet, activity tiles, kit items and optional flags on the kit builder, slides on the slideshow, test entries on the field test log). Drag to reorder, show/hide, and add/remove sections and blocks freely.

**Spec metafields (optional):** the spec-datasheet block can read a product's `specs` metafields, so you can publish each product's real numbers once and have them appear automatically. Manual values work without any metafield setup.

---

## Compatibility

- **Online Store 2.0** — sections on every page, JSON templates, app blocks supported.
- **No app required** for any core feature listed above (spec datasheets, activity merchandising, kit bundles, gallery, predictive search, sticky add-to-cart, gift cards, accounts, etc.).
- **Responsive** — designed mobile-first and tested across modern browsers.
- **App-only (be aware):** a **dynamic fitment / compatibility finder** — the kind that filters gear by a shopper's specific input (size, vehicle, tent model, etc.) — is **not** part of the theme and requires a third-party app. Ridge presents rich *static* spec sheets and use-case/activity merchandising natively; it does not include a dynamic finder engine.

---

## Support

Questions, setup help or bug reports:

**Email:** blackdynamic.corporate@gmail.com

Please include your store URL and a short description (a screenshot helps) so we can assist quickly.

---

## Changelog

### v1.0.0
- Initial release.
- Expedition field-guide design system (sand/stone palette, rust accent, topographic motifs, datasheet components).
- Outdoor/gear sections: spec-datasheet, spec-highlight, activity-merchandising, kit-builder, field-test-log, field-index, trust-bar.
- Full Online Store 2.0 template set + ~40 sections, color schemes, `font_picker` typography, rich-media gallery, predictive search, mobile sticky add-to-cart, AJAX cart drawer, gift cards (QR + recipient), customer accounts, structured data, and two-layer localization.
