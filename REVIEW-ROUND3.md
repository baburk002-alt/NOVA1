# Nova 1 — Review round 3: findings and fixes (v8, 3 December 2026)

Pages checked for the first time: search window, contact page, open filters, empty cart drawer, sold-out product, favorites page, password page, Pashto (right-to-left) homepage — at 375, 768 and 1440px, plus keyboard. Rendered outside Shopify with the theme's real CSS and JavaScript; check once more in the Shopify theme editor.

| # | Level | Problem | Where | Fix | Checked |
| --- | --- | --- | --- | --- | --- |
| 1 | Must fix | Pashto desktop hero: text on the photo, shade on the wrong side | Homepage, >960px, RTL | Shade mirrors in right-to-left | Text 6.5:1 or better |
| 2 | Must fix | "Store owner? Log in" at 1.6:1 | Password page | Muted colour, underlined, 24px target | No findings |
| 3 | Must fix | Sold-out sizes looked available | Product page options | Crossed out + "sold out" for screen readers, updates live as options change | Tested with a 3×2 variant product |
| 4 | Should fix | Filter panel: pill button, cramped Min/Max, 13px checkboxes | Collection → Filter | Own layout: labels above fields, 20px green checkboxes, standard button | Phone + desktop screenshots |
| 5 | Should fix | Contact errors only at the top, not linked to fields; "*" unexplained | Contact page | Error under each field, linked (aria-describedby), summary links to fields, "* Required" | Screen-reader link verified |
| 6 | Should fix | "Sold out" looked like a broken button (faded green + arrow) | Product page | Sand status label, ink-soft text (7:1), no arrow | Screenshot |
| 7 | Nice to have | No way from the search window to all results | Search window | "See all results for “…”" link, hidden when empty | Tested typing and clearing |

Regression: full audit of 15 pages × 3 sizes (no new findings), keyboard test passed, pages not meant to change are pixel-identical to v7.
New texts translated in English, Pashto, French and Dutch.
