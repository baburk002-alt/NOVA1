# Nova 1 — Developer handoff spec (theme v11)

## Overview

Nova 1 is a Shopify Online Store 2.0 theme for a webshop based in Belgium. It sells fashion, footwear, tech and home goods to the EU. It runs in four languages: English (default), Dutch, French and Pashto (right-to-left). Customers browse, add items to a bag (drawer or page) and pay on Shopify's own checkout, which the theme doesn't control. The source of truth for visual decisions is `DESIGN.md`; this spec says how every part behaves so nothing has to be guessed.

Stack: Liquid sections with JSON templates, one stylesheet (`assets/theme.css`) plus `assets/landing.css`, and one dependency-free script (`assets/theme.js`, deferred). Shopify APIs used: Ajax Cart, Section Rendering and Predictive Search. No build step.

| Where | What |
| --- | --- |
| `layout/theme.liquid` | `<html lang dir>`, meta and social tags, font preload, `:root` colours from theme settings, JS strings, live regions |
| `sections/*.liquid` | Every block of the page; `lp-*` are the landing-page sections |
| `snippets/` | `product-card`, `price`, `cart-lines`, `icon`, `pagination`, `lp-text` |
| `locales/*.json` | All storefront text (en, nl, fr, ps): 255 keys, same set in every file |
| `templates/` | JSON page templates, `page.landing.json`, `gift_card.liquid` |

## Layout

- **Content width:** max 1440px, centred. Side gutters: 52px above 960px, 24px from 721–960px, 16px up to 720px.
- **Section rhythm:** `--section-pad` sets the space above and below each section: 96px on desktop, 64px up to 960px, 48px up to 720px.
- **Grids:**
  - Product grid: 4 columns, then 3 at 1200px or narrower, then 2 at 960px or narrower.
  - Category grid: 4 columns, then 2 at 960px or narrower.
  - Product page: 2 columns (gallery / info), stacked at 720px or narrower. The gallery stays in view while you scroll above 960px.
- **Breakpoints:** one set across the whole theme: **1600 / 1200 / 960 / 720 / 380 / 340px**. The landing page uses the same set; v11 moved its 600 and 1100px breakpoints onto 720 and 1200.
- **Direction:** all spacing uses logical properties (`margin-inline-start`, `inset-inline-end`), so Pashto mirrors automatically. Never use `left` or `right`, except for centred elements.

## Design tokens

Always use the variable, never the raw value. All of these are defined in `:root` in `assets/theme.css`. The core colours can also be changed under Theme settings → Colors.

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | #faf9f6 | Page background |
| `--sand` | #eeeae2 | Bands, image wells, disabled-primary fill |
| `--mist` | #edf0e7 | Story band, chips, selected states |
| `--ink` / `--ink-soft` / `--muted` | #272e29 / #464f42 / #656a62 | Text: main / secondary headings / captions (13.2 / 8.1 / 5.3:1) |
| `--green` / `--green-dark` | #234f45 / #193e35 | Primary actions, links, focus ring / hover |
| `--line` / `--line-strong` | #e3e3dc / #d6dccf | Dividers only |
| `--field-border` | #83887e | Field, select, option and stepper edges (3.4:1) |
| `--error` / `--success` / `--warning` | #a44532 / #2f6b3f / #8a5a00 | Status text and borders |
| `--fs-display` `--fs-h1` `--fs-h2` | clamp 44–88 / 36–56 / 28–40px | Hero / page titles / section titles (serif 400) |
| `--fs-h3` `--fs-body-lg` `--fs-body` `--fs-small` `--fs-eyebrow` | 20 / 18 / 16 / 14 / 12px | Sans; nothing under 12px |
| `--space-1` … `--space-10` | 4, 8, 12, 16, 24, 32, 48, 64, 96, 128px | Every margin, padding and gap |
| `--radius-sm` / `--radius-md` / `--radius-pill` | 3 / 8 / 999px | Buttons, inputs, images / cards, tiles / chips, icon buttons |
| `--shadow-float` | 0 18px 40px rgb(36 56 43 / .14) | Drawer, dialogs, toast only |
| `--duration-fast` / `-base` / `-slow` | 200 / 250 / 500ms | Colour changes / small movement / image zoom |
| `--ease-out` | cubic-bezier(.2,.7,.2,1) | All movement |

## Components

| Component | Variants | Inputs (settings / data) | Notes |
| --- | --- | --- | --- |
| Button | primary, secondary (any `.button` without `.primary`), quiet link | label, href or submit | 48px tall (44px in the hero), label 14px/500, icon gap 24px |
| Product card (`snippets/product-card`) | default, sale, sold out, no image | `product` | 4:5 image, name clamped to 2 lines, price, colour dot from `custom.color_hex` |
| Price (`snippets/price`) | single, "From", sale | `product`, `variant` | Sale shows the struck-through old price after the new one, with "Sale price / Regular price" for screen readers |
| Option chips | available, selected, sold out | `product.options_with_values` | Sold out: dashed, crossed out, "sold out" for screen readers; updates live |
| Gallery | 1 image (no controls), 2+ images | `product.media` | Scroll-snap track, arrows, thumbnails, counter; jumps to the variant's image |
| Bag drawer | items, empty, error, recovering | cart, Section Rendering | Native `<dialog>`, 480px wide (full width on phones), slides in from the inline end |
| Search window | empty, results, no results | Predictive Search, 6 products | 250ms debounce; "See all results" link to `/search` |
| Text field | default, focus, error, disabled | label, name, autocomplete | 48px, 16px text, `--field-border`, error under the field |
| Filter panel | closed, open | `collection.filters` | `<details>`; price range fields + 20px checkboxes; applies on submit |
| Trust strip (`lp-trust`) | 3 items | icon, title, text (empty = translation) | Used on the homepage and landing page |
| Announcement | text + link | text, link_label (empty = translation) | Wraps to 2 lines for long translations |
| Footer legal details | filled, missing | legal name, address, KBO/BCE, VAT, email, phone | Missing: reminder shown **only** in the theme editor |

## States and interactions

| Element | State | Behaviour |
| --- | --- | --- |
| Primary button | hover | `--green-dark` fill, moves up 1px |
| Primary button | focus | 2px `--green` outline, 4px offset (white on green bands) |
| Primary button | disabled (Sold out / Unavailable) | `--sand` fill, `--ink-soft` text, `--field-border` edge, no arrow |
| Primary / quick add | loading (`aria-busy="true"`) | Label hidden, 18px spinner, ignores taps; reduced motion: static ring |
| Secondary button | hover | `--sand` fill |
| Text field | focus | `--green` border + 2px `--green` ring; high-contrast mode: 3px system outline |
| Text field | error | `--error` border, `aria-invalid`, message under the field, summary at top links to it |
| Product image | hover (mouse only) | Slight 3D tilt following the pointer; off with reduced motion and on touch |
| Category tile | hover | Image zooms to 105% over `--duration-slow` |
| Add to bag | success | Drawer opens (or a toast if the drawer is off); bag count updates; "Your bag has N items." announced |
| Add to bag | error | Shopify's message under the button (product page) or in a toast (quick add) |
| Bag +/− / remove | after a change | Drawer re-renders from Shopify; on failure it reloads the bag and shows "We couldn't update your bag…" |
| Variant change | while loading | Price reads "Loading price…"; button disabled until confirmed; the URL updates to `?variant=` |
| FAQ / Filter | toggle | Native `<details>`; Enter or Space opens; the + turns 45° when open |
| Dialogs | open / close | Focus moves in; Escape or a backdrop click closes; focus returns to the opener |

## Responsive behaviour

| Width | Changes |
| --- | --- |
| above 1600px | Larger hero (650px tall), more hero padding |
| 1201–1600px | Default desktop layout |
| 961–1200px | Product grid 3 columns |
| 721–960px | Hamburger menu replaces the desktop navigation; hero text sits **above** the photo on sand; product and category grids 2 columns; trust strip stays 3 columns |
| up to 720px | Phone layout: product page stacked, gallery arrows hidden (swipe), trust strip 1 column, landing buttons full width, 16px gutters |
| up to 380 / 340px | Category tile titles drop to `--fs-h3` and captions may wrap (320px phones, text spacing) |

The main button must be visible without scrolling on a 375×812 phone; this is tested on the homepage and the landing page.

## Content specs and edge cases

| Content | Limit / rule | What happens beyond it |
| --- | --- | --- |
| Product name in cards | 2 lines (about 50 characters) | Clamped with "…" in cards; full name on the product page and for screen readers |
| Announcement | about 60 characters in English | Wraps to 2 lines; French and Dutch run up to 30% longer |
| Hero heading | 3 short lines, about 35 characters | Wraps further; keep the last word for the green italic accent |
| Button labels | about 24 characters | Wraps inside the button; avoid it |
| Badge | 1–2 words, about 12 characters | No truncation; keep it short |
| FAQ question | about 80 characters | Wraps |
| Prices | Shopify money format, EUR | Stay left-to-right inside Pashto text; never wrap mid-price |

- **Empty states:** empty bag ("Your bag is empty." + Shop all), no search results, empty collection (with "Clear filters"), no favourites, no blog posts, and 404. Each has its own text in all 4 languages.
- **Missing data:**
  - Product without an image: a sand-coloured box with a light outline graphic.
  - Collection without products: an "add products" note, shown only in the theme editor (fixed in v11; customers saw it before).
  - Empty section settings: the built-in translated text.
  - Missing legal details: a reminder shown only in the theme editor.
- **Slow connection:** the button spinner shows while adding. The price reads "Loading price…". Images lazy-load on a sand background with fixed width and height, so the page doesn't jump. Fonts use `font-display: swap` and are preloaded.
- **Failures:** if the bag can't be loaded, the old bag display is hidden and a "Retry loading cart" button appears, plus an "Open full cart" link. Without JavaScript, the bag page form, filters, sort and the contact form still work.
- **International text:** test every change in French and Dutch (longest) and Pashto (right-to-left). Never put text in images.

## Motion

| Element | Trigger | Animation | Duration | Easing |
| --- | --- | --- | --- | --- |
| Bag drawer | open | Slides in from the inline end (left in RTL) | `--duration-base` | `--ease-out` |
| Search / menu dialog | open | Fades in and rises 12px | `--duration-base` | `--ease-out` |
| Toast | show | Rises in; hides after 3.5s | `--duration-base` | `--ease-out` |
| Category tile image | hover | Zooms to 105% | `--duration-slow` | `--ease-out` |
| FAQ sign | open | Turns 45° | `--duration-base` | `--ease-out` |
| Colour, border, opacity | hover / focus | Cross-fade | `--duration-fast` | linear |
| Loading spinner | `aria-busy` | Rotates | 700ms, repeating | linear |

All motion switches off with `prefers-reduced-motion: reduce`, using a global rule plus a static spinner.

## Accessibility

- **Target:** WCAG 2.2 AA. The current status is in `ACCESSIBILITY-REVIEW.md`.
- **Focus order:**
  1. Skip link
  2. Announcement link
  3. Logo
  4. Navigation
  5. Search, favourites, bag
  6. Page content, in reading order
  7. Footer menus
  - Product cards have 3 stops each (favourite, quick add, name); the image link is skipped.
- **Landmarks:** `header`, `main#main` (skip-link target), `footer`. Each `nav` is named: main navigation, the two footer menus, pagination, categories.
- **Dialogs:** native `showModal()`; Escape closes them; focus returns to the opener.
- **Announcements:**
  - Bag count: polite region `#A11yAnnounce`.
  - Toast: `role="status"`.
  - Price: `aria-live` on the price block.
  - Gallery counter: polite.
  - Form errors: `role="alert"`.
- **Labels:** every icon button has a translated `aria-label`; prices carry "Sale price / Regular price"; sold-out options say "sold out".
- **Keyboard:** everything works with Tab, Enter, Space and Escape. The gallery track scrolls with the arrow keys once focused.
- **Contrast:**
  - Text: 4.5:1 or better.
  - Field edges and focus rings: 3:1 or better.
  - Text on photos: at least 4.5:1 against the real pixels (the hero measures 6.4:1 or better).
- **Tap targets:** 24px minimum, 44px on card icon buttons.
- **Before release:** test the change at 320px and with WCAG text spacing.

## v12 addendum: colour tokens added

| Token | Value | Use |
| --- | --- | --- |
| `--on-dark` | #fff | Text and icons on green or photos |
| `--on-green-soft` | #d9e5dd | Secondary text on green |
| `--on-green-muted` | #b9cdc1 | Small print on green |
| `--on-green-error` | #ffd9cf | Errors on green |
| `--on-green-focus` | #f4f1db | Focus ring on green |
| `--paper-glass` | #faf9f2e0 | Badges and round buttons over photos |
| `--on-photo-line` / `-strong` | #ffffff6e / #ffffffb3 | Thin borders over photos |
| `--sage-strong` / `--sage-soft` / `--sage-light` | #7b8574 / #a8b0a0 / #9bab87 | Decorative lines, arrows, symbols |
| `--swatch-edge` | #00000012 | Outline around light colour swatches |
| `--field-bg` | #fff | Inside text fields |
| `--sheen`, `--video-bg`, `--notice-bg`, `--notice-line` | — | Image hover, video letterbox, editor-only reminders |

Font sizes are now in rem (1rem = 16px by default). Search and variant requests use AbortController.

## v13 addendum: spacing, type and layer tokens

- Spacing: only `--space-1`…`--space-10` (4–128px). Page edges use `--page-gutter` (52px desktop).
- Line height: `--lh-display` 1 · `--lh-heading` 1.08 · `--lh-ui` 1.4 · `--lh-body` 1.6 · `--lh-relaxed` 1.8.
- Letter-spacing: `--tracking-eyebrow` 0.13em · `--tracking-label` 0.08em · `--tracking-heading` -0.01em · `--tracking-display` -0.018em.
- Layers: `--z-raised` 1 · `--z-control` 5 · `--z-header` 25 · `--z-toast` 80 · `--z-skip` 100.
- Full list: `design-system/tokens.json` (78 tokens).
