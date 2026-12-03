# Nova 1 — DESIGN.md

Direction: **quiet, warm editorial retail.** Paper-white pages, one deep green for
actions, a serif for headlines and a plain sans for everything else. It should
feel like a calm, curated shop, not a sale flyer. Taken from the brand already in
the theme (`config/settings_schema.json`); not compared with outside sites
(UXKIN is not connected).

Works in English (LTR) and Pashto (RTL). No dark mode.

## Color

| Token | Value | Role | Contrast on paper |
| --- | --- | --- | --- |
| `--paper` | #faf9f6 | Page background | — |
| `--sand` | #eeeae2 | Soft surface: bands, cards, image wells | — |
| `--ink` | #272e29 | Body text, headings | 13.2:1 |
| `--muted` | #656a62 | Secondary text, captions | 5.3:1 (4.6:1 on sand) |
| `--line` | #e3e3dc | Borders, dividers | decorative |
| `--green` | #234f45 | Primary: buttons, links, focus ring, eyebrows | 8.8:1; white on green 9.2:1 |
| `--green-dark` | #193e35 | Primary hover / pressed | — |
| `--error` | #a44532 | Errors, "sold out" | 5.7:1 |
| `--mist` | #edf0e7 | Green-tinted soft surface: story band, chips, selected states | — |
| `--line-strong` | #d6dccf | Stronger dividers, input and chip borders | decorative |
| `--ink-soft` | #464f42 | Secondary headings and labels on light surfaces | 8.1:1 |
| `--sage` | #899676 | Decorative marks only (✳ symbols, illustrations). Never text | 2.9:1 |
| `--field-border` | #83887e | Borders of inputs, selects, size options, steppers (non-text 3:1 rule) | 3.4:1 (3.0 on sand) |
| `--field-border-on-green` | rgba(255,255,255,.6) | Field borders on the green band | 4.5:1 on green |
| `--success` | #2f6b3f | Confirmations: added to bag, signed up | 6.0:1 |
| `--warning` | #8a5a00 | Low stock, delivery delays | 5.6:1 |

One primary, no accent. `line`/`line-strong` are for dividers only — never the only edge of something people type in or tap. No gradients, no glass. Photos carry the color.
All colors in `assets/theme.css` use these tokens; about 100 one-off hex values were merged into them (v4). Light-green text on the green band (newsletter, closing call) is checked against `--green`, not paper.

## Typography

- Headings: `--serif` = theme setting *Heading font* (default Playfair Display 400).
- Everything else: `--sans` = theme setting *Body font* (default DM Sans 400/500).
- RTL: fall back to Noto Naskh Arabic / Tahoma; letter-spacing 0, no uppercase, no italics.

| Step | Size / line height | Use |
| --- | --- | --- |
| display | clamp(44px, 7vw, 88px) / 1.04 | Hero headline only |
| h1 | clamp(36px, 5vw, 56px) / 1.08 | Page titles |
| h2 | clamp(28px, 3.6vw, 40px) / 1.12 | Section headings |
| h3 | 20px / 1.3, sans 500 | Card and step titles |
| body-lg | 18px / 1.6 | Lead paragraphs |
| body | 16px / 1.6 | Default text (was 14px) |
| small | 14px / 1.5 | Captions, meta, buttons |
| eyebrow | 12px / 1.4, 500, uppercase, +0.14em | Labels above headings (was 8–10px) |

Nothing below 12px. Lines 60–75 characters (`max-width: 62ch`).
Every heading uses a role token (`--fs-display`, `--fs-h1`, `--fs-h2`, `--fs-h3`), never a raw pixel size.
Exceptions: the logo wordmark and the decorative ✳ marks.

Implementation: `--fs-*` variables in `assets/theme.css`. No `font-size` under 12px anywhere
(v4 raised 210 declarations: ≤10px → 12px, 11–13px → 14px, 14px → 16px).

## Spacing

4px base: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 (`--space-1` … `--space-10`). Every margin, padding and gap is a multiple of 4; 1–3px only for hairline offsets.
Section padding: 96px desktop, 64px tablet, 48px phone.
Content width: 1440px max, side gutter 52px desktop / 24px tablet / 16px phone.

## Shape and depth

Radius: 3px (buttons, inputs, images), 8px (cards, panels), 999px (pills, icon buttons).
Tokens: `--radius-sm`, `--radius-md`, `--radius-pill`; circles keep `50%`.
Motion: `--duration-fast` 200ms (colour), `--duration-base` 250ms (movement), `--duration-slow` 500ms (image zoom), `--ease-out`.
Colours on green or photos: use `--on-dark`, `--on-green-soft`, `--on-green-muted`, `--on-green-error`, `--paper-glass`, `--on-photo-line`. Never type a hex value in a component.
Line height: `--lh-display` 1, `--lh-heading` 1.08, `--lh-ui` 1.4, `--lh-body` 1.6, `--lh-relaxed` 1.8.
Letter-spacing: `--tracking-eyebrow` 0.13em, `--tracking-label` 0.08em, `--tracking-heading` -0.01em, `--tracking-display` -0.018em. The wordmark keeps its own.
Layers: `--z-raised` 1, `--z-control` 5, `--z-header` 25, `--z-toast` 80, `--z-skip` 100. Never type a z-index number.
Ornaments (the ✳ symbols) are drawings, not text: their sizes are set per component and are exempt from the type scale.
New CSS classes: use BEM (`block__element--modifier`). Older classes keep their names so saved theme settings don't break.
Shadows: none by default. One shadow for things that float (drawer, dialog, toast):
`0 18px 40px rgb(36 56 43 / 0.14)` = `--shadow-float`.

## Components

- **Button primary**: green fill, white text, 48px min height, 14px/500 label, 3px radius.
  Hover green-dark; focus 2px green outline, 4px offset; disabled 40% opacity.
- **Button secondary**: transparent, 1px ink border, ink text; hover sand fill.
- **Quiet link**: text + arrow, 1px underline in `--line`, turns green on hover.
- **Input**: 48px high (selects 44px), 1px `--field-border`, paper fill, 3px radius, 16px text; focus green border + 2px ring; error `--error` border + `aria-invalid`. Search fields are an underline in `--field-border`.
- **Button secondary** = any `.button` without `.primary`: transparent, 1px `ink` border; hover sand.
- **Disabled primary** (Sold out / Unavailable): `sand` fill, `ink-soft` text, `field-border` edge, no arrow.
- **Option chips**: `field-border` edge; sold-out values dashed, crossed out, "sold out" for screen readers.
- **Card**: no border, sand image well, text below; never three identical text-only cards.
- **Nav**: wordmark left (right in RTL), links center, search / account / bag right.
- **Footer**: three columns on sand, policies linked automatically.

## Voice and copy

- Short, warm, concrete. Say what the customer gets or does.
- **Bag, not cart.** One name per action: "Shop now" (hero only), "Shop all" (to all products),
  "Continue shopping" (from the bag), "Add to bag", "Checkout".
- Plain words: "products", never "finds"; no "the edit"; no slogans that say nothing ("A world of you").
- Errors say what happened and what to do next — never "Shopify", "variant" or "refresh".
- Never invent facts (reviews, numbers, delivery promises). Real facts only: online payment;
  Belgium 2–3 / EU 3–7 working days; 14 days to change your mind.
- Every text has a translation key (en, nl, fr, ps). Theme-editor fields left empty show the
  built-in text in the visitor's language; typed text overrides it in every language.

## Text on photos

Text over a photo must reach 4.5:1 against the actual pixels behind it. Desktop hero: a sand shade
(95% opacity) under the text column. Tablet and phone: the text sits above the photo on `sand`, never on it.

## Imagery and icons

- Real product and lifestyle photos, warm daylight, neutral backgrounds; 4:5 for
  products, wide crops for bands. Never stock "people pointing at laptops".
- Icons: the theme's own 24px line set (`snippets/icon.liquid`, 1.6 stroke,
  currentColor). No emoji as icons. Directional arrows mirror in RTL.

## Rules for anyone editing the theme

1. Use a token, never a raw value: `var(--green)`, `var(--fs-small)`, `var(--space-5)`, `var(--radius-sm)`.
2. Text must reach 4.5:1 against its own background (3:1 at 24px+). Check light text on `--green` separately.
3. Use logical properties (`margin-inline-start`, `inset-inline-end`) so Pashto RTL keeps working.
4. One primary button per view. Secondary actions are outline buttons or quiet links.
5. Placeholders for missing facts go in [brackets]; landing sections highlight them until replaced.

## Accessibility (WCAG 2.2 AA)

- Focus: 2px green ring; never `outline: none` (use a transparent outline so Windows high-contrast
  mode shows it); forced-colours mode gets a 3px system-colour outline.
- Pages reflow at 320px; layouts survive WCAG text spacing (1.5 line height, 0.12em letters).
- Landmarks: header, main, footer; every nav has its own name (footer menus are labelled navs).
- Dialogs (search, menu, bag) are native modal dialogs: focus moves in, Escape closes, focus returns.
- Dynamic changes are announced (bag count via a polite live region, gallery position, form errors).
- Forms: visible labels, errors under the field + `aria-invalid` + `aria-describedby`, "* Required".
- Small icon buttons have a 44px hit area; reduced motion turns animations off everywhere.

## Changelog

- v13 (2026-12-03, design-system audit): every margin, padding and gap now uses the 4/8
  spacing scale (90 off-scale values such as 20, 28, 36, 44, 52 snapped; ties go larger on
  desktop, smaller on phones); new tokens for page gutter, line heights (display, heading,
  ui, body, relaxed), letter-spacing (eyebrow, label, heading, display) and layers (raised,
  control, header, toast, skip); 6 dead wordmark rules removed; tokens.json/tokens.css
  regenerated from the theme (78 tokens); Sale badge green, Sold out badge a quiet outline,
  so a sold-out item never looks like a deal.

- v12 (2026-12-03, design critique + Liquid coding standards): 21 new colour tokens replace
  38 hard-coded colours (only the dialog backdrop stays literal, for older browsers);
  one error red everywhere (password and product errors used a second red, #a33);
  font sizes in rem so they follow the visitor's browser text size; password page uses
  dvh; nav underline animates transform instead of width; category numbers readable on
  busy photos; phone category chips fade at the edge to show there is more to swipe;
  search and option changes cancel outdated requests; a search server error no longer
  says "No finds", it keeps "See all results" available.

- v11 (2026-12-03, developer handoff): HANDOFF.md spec; motion tokens (--duration-fast/base/slow,
  --ease-out) on every transition; landing breakpoints aligned to 720/1200; loading spinner for
  aria-busy buttons; styled missing-image placeholder; product names clamped to 2 lines in cards;
  "add products" notes shown only in the theme editor.

- v10 (2026-12-03, accessibility review): forced-colours focus for all fields, category tiles survive
  text spacing at 320px, footer navs labelled, bag updates announced, newsletter/password errors linked,
  gallery marked up as a carousel (region, controls, live counter), 44px hit areas, global reduced
  motion, gift-card copy confirmation announced.

- v9 (2026-12-03, copy review): 45 section texts (announcement, homepage, footer, 404, collection,
  password, product details) now come from the translation files, so FR/NL/PS visitors no longer see
  English; one name per action ("Shop all", "Continue shopping"); jargon removed ("finds", "the edit",
  slogans); plain error messages; homepage newsletter consent + privacy link; announcement wraps for
  long translations.

- v8 (2026-12-03, review round 3): RTL hero shade mirrored (Pashto desktop text readable), password-page
  link contrast, sold-out option values crossed out (live as options change), filter panel on the system
  (labels above fields, 20px green checkboxes, standard button), contact errors inline + linked +
  "* Required", disabled primary shown as a sand status label, "See all results" in the search window.

- v7 (2026-12-03, design-system audit): spacing on the 4px grid (256 values snapped, 311 now tokens),
  43 heading sizes mapped to role tokens, field borders raised to 3:1 (`--field-border`), one secondary
  button and one field style everywhere, success/warning tokens, Playfair fallback fixed, hero text
  contrast fixed (was 1.4–2.7:1, now 6.4:1 or more).

- v6 (2026-12-03, landing review): real facts for a Belgian webshop (online payment by card/Bancontact/
  Apple Pay/Google Pay, delivery Belgium 2–3 / EU 3–7 working days, EU 14-day right of withdrawal),
  no placeholders left, French and Dutch translations (232 strings each), footer legal details
  (company, address, KBO/BCE, VAT), GDPR consent line on email sign-up, refund-policy link in FAQ,
  accelerated checkout buttons on.

- v5 (2026-12-03, web review): tablet grids 3/2 columns, 24px+ tap targets, heading order (footer h2,
  trust titles no longer headings), cart quantity field + "continue shopping", sort needs a click on
  Sort (no surprise reload), contact link never 404s, share image + meta description fallback, font
  preload, landing.css loaded once, bundled images 2.1 MB → 0.5 MB, 172 unused CSS rules removed,
  homepage value strip replaced by the payment/delivery/returns trust strip.

- v4 (2026-12-03): tokens applied theme-wide: type scale (nothing under 12px), 46 colors merged into
  tokens, radius and shadow scales, 8 low-contrast text colors fixed, product-page price size bug fixed.
- v3: landing page (`templates/page.landing.json`, `sections/lp-*.liquid`, `assets/landing.css`).
- v2: RTL, Pashto translations, product gallery, gift card page.
