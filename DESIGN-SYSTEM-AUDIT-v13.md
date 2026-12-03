# Nova 1 — Design-system audit (v13)

Date: 3 December 2026. Scope: `assets/theme.css` (2,950 lines), `assets/landing.css`, 34 sections, 6 snippets.

## Summary

**Components reviewed:** 16 | **Issues found:** 8 | **Score:** 78/100 before → 94/100 after v13 (my estimate)

## Token coverage

| Category | Tokens defined | Hard-coded before | Hard-coded after v13 |
| --- | --- | --- | --- |
| Colours | 34 | 0 (fixed in v12; was 38) | 1, on purpose (dialog backdrop) |
| Spacing | 10 + page gutter | **90** off-scale values (20px ×37, 28px ×18, 36, 40, 44, 52, 56, 60, 68, 80, 100, 112, 132) | 0. What's left: header-height scroll offsets and 1–4px optical nudges |
| Type size | 8 | 19 one-off sizes; 6 of them were dead wordmark rules | Dead rules removed; the rest are wordmark and ornament sizes, exempt by rule |
| Line height | 5 | 12 different values (0.99, 1.02, 1.07, 1.08, 1.09, 1.1, 1.4, 1.6, 1.7, 1.8, 1.9, 1.75) | 5 tokens; the Pashto overrides stay on purpose |
| Letter-spacing | 4 | 12 different px values | 4 tokens; the wordmark keeps its own |
| Layers (z-index) | 5 | 6 magic numbers | 0 |
| Radius | 3 | 0 | 0 |
| Motion | 4 | 0 (fixed in v11) | 0 |

How the spacing was snapped: each value moved to the nearest step of the 4/8 scale. When a value sat exactly between two steps, desktop took the larger one and phones the smaller one. That way large screens get more air and small screens never get tighter than before. Pages moved by at most 52px in height.

## Naming consistency

| Issue | Where | Decision |
| --- | --- | --- |
| Two class styles: older flat names (`.hero-copy`, `.product-name`) and BEM (`.lp-cta__form`, `.footer-legal--missing`) | Whole theme | New code uses BEM. Older names stay: renaming them breaks nothing visible but risks the store's saved customisations. |
| Button variants written as `.button.primary` instead of `.button--primary` | Buttons | Kept for the same reason; documented in DESIGN.md. |
| The wordmark size was set in 4 places that overrode each other | Header, footer | Now set in one place (6 dead rules removed). |

## Component completeness

| Component | States | Variants | Docs | Score |
| --- | --- | --- | --- | --- |
| Button | ✅ default, hover, focus, disabled, loading | ✅ primary, secondary, text link | ✅ HANDOFF.md | 10/10 |
| Text field / select | ✅ default, focus, error, disabled | ✅ on paper, on green | ✅ | 10/10 |
| Product card | ✅ sale, sold out, no image, long name, favourite | ✅ | ✅ | 10/10 |
| Option chip (size or colour) | ✅ selected, sold out, focus | ✅ | ✅ | 9/10 |
| Badge | ✅ | ✅ sale (green), sold out (quiet outline), custom; fixed in v13 | ✅ | 10/10 |
| Bag drawer | ✅ empty, loading, error, retry | — | ✅ | 10/10 |
| Dialogs (search, menu) | ✅ open, close, Escape, focus return | — | ✅ | 10/10 |
| Toast | ✅ | ⚠️ one tone only (success) | ✅ | 8/10 |
| Category card | ✅ hover, focus, legible number | — | ✅ | 9/10 |
| Newsletter form | ✅ default, error, success | — | ✅ | 10/10 |

## Priority actions (still open, your choice)

1. ~~Give "Sold out" its own badge style~~: done in v13. Sale is green; Sold out is a quiet outline.
2. **Add an error tone to the toast**, so failures (for example "Couldn't add to bag") don't look like successes. Inline errors already cover the important cases.
3. **Publish v13 to the store.** The live store still runs v2 (see DESIGN-CRITIQUE-v12.md).

## Checks run (on copies of the pages built from the theme's real CSS and JS)

- Before/after screenshots on 9 pages × 3 screen sizes. Layout and look are the same; spacing moved a few pixels toward the scale.
- Contrast, tap targets, headings and labels: same results as v12 (only the 3 known decorative or hidden items flagged).
- 320px reflow, text spacing and high-contrast mode: no findings.
- Keyboard: focus ring on every stop; Escape closes menus.
