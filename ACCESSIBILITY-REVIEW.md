# Nova 1 — Accessibility review (v10, 3 December 2026)

Standard: WCAG 2.2 level AA, plus the Shopify theme accessibility patterns (landmarks, dialogs, carousels, forms, cart drawer, prices, filters).

How it was checked, on 12 page types (home, collection, filters, product, sold-out product, bag, contact, password, 404, landing in English and Pashto, Pashto homepage):
- Rendered in Chrome at 320, 375, 768 and 1440px.
- Reflow test at 320px (1.4.10) and text-spacing test (1.4.12).
- Windows high-contrast simulation (forced colours) for every focusable element.
- Contrast of text, field borders and text on photos; tap target sizes; heading order; labels and names.
- Keyboard-only run; dialogs opened and closed by keyboard; screen-reader announcements read from the page.

Pages were rendered outside Shopify with the theme's real CSS and JavaScript; check once more in the Shopify theme editor.

## Problems found and fixed

| # | WCAG | Problem | Where | Fix | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | 2.4.7 / 1.4.11 | In Windows high-contrast mode, text fields, selects and quantity boxes showed **no focus indicator** (focus was drawn with a shadow, which that mode removes) | Contact, password, bag, filters, sort, landing sign-up | Transparent outline instead of "none" + forced-colours rule with a system-colour outline | 0 failures |
| 2 | 1.4.12 | With increased text spacing at 320px, category tiles **clipped their captions** | Homepage categories | Tiles keep their shape but grow when text needs room; titles shrink only on screens ≤340px | 0 failures; normal phones unchanged |
| 3 | 1.3.1 / 2.4.1 | Footer link groups were not navigation landmarks | Footer, every page | Two labelled `<nav>` regions (named by their headings) | — |
| 4 | 4.1.3 | Bag changes (add, +/−, remove) were **not announced** to screen readers | Bag drawer, quick add | Polite live region: "Your bag has 3 items." (4 languages) | Tested |
| 5 | 3.3.1 | Newsletter and password errors not linked to their field | Homepage newsletter, password page | `aria-invalid` + `aria-describedby` | — |
| 6 | 1.3.1 / 4.1.2 | Product image gallery had no carousel semantics; arrows didn't say what they control; position not announced | Product page | Region "carousel", arrows `aria-controls`, live "2 / 4" counter | — |
| 7 | 2.5.8 (+ mobile guidance) | Favorite and quick-add buttons are 34px (bag +/− 28px) | Product cards, bag drawer | 44px invisible hit area on card buttons; bag +/− 32px | — |
| 8 | 2.3.3 | Some transitions ignored "reduce motion" | Site-wide | Global reduced-motion rule | — |
| 9 | 4.1.3 | Gift card "Code copied" only changed the button text | Gift card page | Status message announced | — |

## Already compliant (re-tested)

- Skip link to main content; one `<h1>` per page; headings in order.
- Native modal dialogs for search, menu and bag: focus moves in, Escape closes, **focus returns to the button that opened it** (tested).
- All text 4.5:1 or better (large 3:1), field borders 3:1, text on photos 6.4:1 or better, in LTR and RTL.
- No sideways scrolling at 320px; every image has alt text; every field has a visible label; every button has a name.
- Sold-out options use strikethrough + text, not colour alone; prices have "Sale price / Regular price" for screen readers.
- `lang` and `dir` set per language (Pashto right-to-left).

## Not testable here — please check in Shopify

- **Checkout:** Shopify hosts it, not the theme.
- **Apps you install:** reviews, chat, cookie banner. Check that each one is keyboard-usable.
- **A real screen reader** (VoiceOver or NVDA) pass on the live store. My checks read the accessibility attributes but don't replace a real person using one.
