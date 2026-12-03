# Nova 1 — Landing page review and launch checklist (v6 landing review, applies to v7)

## What was checked

The landing page in English, French, Dutch and Pashto, each on a phone (375px), tablet (768px) and desktop (1440px), plus keyboard-only use. Result: no sideways scrolling, every text passes contrast, every tap target is at least 24px, headings are in order, every image and field is labelled, and every keyboard stop shows a focus ring. Pages were rendered outside Shopify with the theme's real CSS and sample products; check once more in the Shopify theme editor.

## Problems found on the landing page, and the fix

| # | Problem | Fix |
| --- | --- | --- |
| 1 | 11 yellow [placeholders] instead of facts (payment, delivery, returns, FAQ answers) | Real facts written in all four languages |
| 2 | Return rule missing; a "no returns" rule would break EU law | 14-day right of withdrawal, refund within 14 days, as EU law requires |
| 3 | Delivery times unknown; worldwide promise you can't keep | Belgium 2–3 working days, rest of EU 3–7 working days; outside the EU: "contact us first" |
| 4 | Payment text vague | Card, Bancontact, Apple Pay, Google Pay, paid at checkout |
| 5 | No company identity anywhere (required for Belgian webshops) | Footer → Legal details: name, address, KBO/BCE number, VAT number, email, phone. Until filled, a reminder shows **only to you** in the theme editor |
| 6 | Email sign-up had no consent text or privacy link (GDPR) | Consent line + link to your privacy policy |
| 7 | "Details in our refund policy" was not a link | Links to your refund policy |
| 8 | Only English and Pashto; most Belgian customers read Dutch or French | Full French and Dutch translations (232 texts each) |
| 9 | Fast checkout buttons (Shop Pay, Apple Pay, Google Pay) were off | Turned on (they appear once Shopify Payments is active) |
| 10 | Two promises I had written that you never made ("answer within 2 days", "tracking email") | Removed |

Earlier versions already fixed: layout on tablet, tap targets, heading order, sort button, image sizes (2.1 MB → 0.5 MB), unused code, design tokens, RTL for Pashto.

## Assumptions — change them if they are wrong

- **Delivery:** Belgium 2–3 working days, other EU countries 3–7 working days, based on typical bpost times. No delivery outside the EU.
- **Returns:** the legal minimum — 14 days from delivery, refund within 14 days. Who pays return postage is decided in your refund policy.
- **Contact:** your Contact page if it exists, otherwise your store email.

To change any text: Online Store → Themes → Customize → the section → type your own text (empty = built-in text). Or Online Store → Themes → … → Edit default theme content.

## Launch checklist — Shopify settings only you can do

1. **Upload:** Online Store → Themes → Add theme → Upload zip → `nova-1-theme-v13.zip`.
2. **Payments:** Settings → Payments → activate **Shopify Payments**; turn on Bancontact, Apple Pay, Google Pay.
3. **Currency and market:** store currency **EUR**; Settings → Markets: Belgium + the EU countries you ship to.
4. **Shipping:** Settings → Shipping and delivery → zones "Belgium" and "EU" with your rates and the times above.
5. **Legal details:** Customize → Footer → Legal details: company name and legal form, address, KBO/BCE number, VAT number, email, phone.
6. **Policies:** Settings → Policies → refund (include the 14-day withdrawal right and a withdrawal form), privacy, terms of service, shipping. Shopify can generate templates; have them checked.
7. **Cookie banner (GDPR):** Settings → Customer privacy → turn on the cookie banner for the EU.
8. **Languages:** Settings → Languages → add and publish **Dutch** and **French** (and Pashto if you want it).
9. **Landing page:** Online Store → Pages → Add page → template **landing** → save; choose your hero photo and best-seller collection.
10. **Content:** add your real products and photos, a logo, and a social sharing image (Theme settings → Logo & brand).
11. **Test:** remove the store password, place one real order, then refund it.
12. **Proofreading:** have a native speaker read the Dutch, French and Pashto texts.
