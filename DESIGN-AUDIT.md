# Nova 1 — Design-system audit (v7, 3 December 2026)

Checked against DESIGN.md and the design-system rules: one colour per role, a short type scale, one spacing scale, one radius and shadow set, consistent components, readable text everywhere. UXKIN (real-site comparison) was not connected, so the direction comes from your own brand, not from other websites.

How: every page (home, collection, product, cart, cart drawer, menu, 404, landing in 4 languages) rendered at 375, 768 and 1440px with the theme's real CSS; contrast measured against the real pixels, including text on photos; keyboard-only test. Pages were rendered outside Shopify with sample products.

## Problems found and fixed

| # | Problem | Severity | Fix |
| --- | --- | --- | --- |
| 1 | Hero text over the photo unreadable: 1.4:1 (tablet), 1.7:1 (phone), 2.7:1 (desktop description); 4.5:1 needed | Must fix | Desktop: stronger sand shade behind the text column. Tablet/phone: text above the photo on sand. Now 6.4:1 or better everywhere |
| 2 | Field borders 1.2–1.3:1 (cart quantity, product quantity, size options, contact form); 3:1 needed so people see where to type | Must fix | New `--field-border` #83887e (3.4:1); on the green band 60% white (4.5:1) |
| 3 | Spacing: 284 of 491 values off the 4px grid (13, 17, 22, 26px…) | Should fix | All snapped to the 4px grid; 311 now use `--space-*` tokens |
| 4 | 37 different raw heading sizes (20–96px), phone hero headline 71px | Should fix | 43 rules mapped to the 4 heading roles (display, h1, h2, h3); phone hero now 44px |
| 5 | Grey "Update quantities" button — a third button style | Should fix | Every non-primary button is the outline secondary |
| 6 | Fields styled differently on every page | Should fix | One field style: 48px, 16px text, field border, green focus ring, red error border |
| 7 | No success / warning colours | Should fix | `--success` #2f6b3f (6.0:1), `--warning` #8a5a00 (5.6:1) |
| 8 | CSS fallback font (Libre Caslon) differed from the theme setting (Playfair Display) | Nice to have | Fixed to Playfair Display |

## Checked and fine

- No text under 12px; all text 4.5:1 or better (large 3:1); no sideways scrolling at any size.
- One primary (green), calm neutrals, no gradients except the photo fades, no glass, no emoji icons.
- One icon set; radius scale (3 / 8 / pill) and one shadow used everywhere.
- Every keyboard stop shows a focus ring; menu closes with Escape; FAQ opens with Enter.
- The main button is visible on a phone without scrolling.

## Decisions still yours

- **Dark mode:** none (a deliberate choice for a warm paper look). Say if you want one.
- **Your own fonts or logo:** upload a logo in Theme settings → Logo & brand; fonts can be changed under Typography.
- **Native-speaker check** of the Dutch, French and Pashto text.

The online design system page (tokens, components, brand book) is updated to v7 as well.
