# Nova 1 — Design critique and coding-standards review (v12)

Date: 3 December 2026. Checked against: the design-critique framework (first impression, usability, hierarchy, consistency, accessibility), the Liquid theme coding standards (tokens, logical properties, defensive CSS, modern JS), and the live store nova1.shop.

## 0. The biggest gap: your live store is 10 versions behind

Your store's live theme is **nova-1-theme-v2**. None of the fixes from v3 to v12 are on the store. That covers the landing page, the design system, accessibility, copy, EU delivery and returns text, and the handoff fixes. Customers still see the old version, including:

- hero text over the photo, hard to read on phones;
- a white email field on the green newsletter;
- 9px text in the hero corner.

**What to do:**
1. In Shopify admin, go to Online Store → Themes → Add theme → Upload zip file.
2. Choose `nova-1-theme-v13.zip`. It arrives unpublished, so nothing changes for customers yet.
3. Click Customize and check the pages.
4. Fill in the legal details in Theme settings, then publish.

## 1. Store content and settings (not theme code; only you can decide these)

I checked these on the live store and changed none of them.

| Finding | Severity | What to do |
| --- | --- | --- |
| "Trending now" shows Shopify sample products: Gift Card (sold out, shown first), "Selling Plans Ski Wax", a snowboard, and a long jacket title. | 🔴 Critical | Add your real products. Then point Trending at a collection of your best sellers, and archive the samples. |
| The only store policy is **Privacy**. There's no Refund, Shipping, Terms or Contact information policy. Belgian/EU shops must show the 14-day withdrawal right, delivery terms and company identity. | 🔴 Critical | Settings → Policies. Write the Refund policy (14-day withdrawal), Shipping policy (Belgium 2–3 working days, EU 3–7) and Terms. Have a professional check the legal text. |
| The Fashion, Footwear, Tech and Home cards point to collections that don't exist. The store has only "Home page", "Automated Collection" and "Hydrogen". | 🔴 Critical | Create those 4 collections, or change each card's link in Customize. |
| The store time zone is **America/New_York** for a Belgian business. | 🟡 Moderate | Settings → General → Time zone → (GMT+01:00) Brussels. Otherwise order times, reports and scheduled sales are 6 hours off. |
| The footer menu has only "Search". | 🟡 Moderate | Online Store → Navigation → Footer menu. Add Shipping, Returns, Contact and Terms. |
| A small green square sits in the middle of the hero photo on the live store. It isn't in the theme's code. | 🟡 Moderate | Probably an app's floating button (chat, reviews, etc.). Check Customize → App embeds and move or turn it off. |

## 2. Design critique (theme)

**Overall impression:** the brand reads as calm and premium: serif headings, a sage and paper palette, real photography. The hero clearly says what the store is and where to start. The biggest remaining design risks were small consistency and legibility slips, listed below.

| Finding | Severity | Fix in v12 |
| --- | --- | --- |
| Category numbers (01–04) sat on a see-through chip. On busy photos like the "Home" olive branches, "04" was hard to read. | 🟡 Moderate | The chip is now 88% solid paper, so it reads on any photo. |
| On phones the category chips scroll sideways with no scrollbar. Only 3 of 6 show, and nothing told people there were more. | 🟡 Moderate | The far edge fades, and the fade disappears once the last chip is in view. Mirrored for Pashto. |
| Two different error reds: the password page and product errors used #a33, everything else used the error token. | 🟢 Minor | One error red everywhere; a leftover `!important` was removed. |
| Product description text used an off-palette grey (#697260). | 🟢 Minor | Uses `--muted`, which is also a little more readable. |
| Three slogans compete in the footer, and the hero has a third tagline. | 🟢 Minor | Not changed (it's your copy). Consider keeping one footer slogan. |

**What works well:**
- Clear reading order: hero → categories → trending → story → newsletter.
- One primary green for actions.
- Generous white space.
- Real product photos.
- Consistent card shapes.

## 3. Coding-standards review (Liquid theme standards)

| Finding | Fix in v12 |
| --- | --- |
| 38 hard-coded colours in components. | 21 named tokens in `:root`. Components use only tokens. The dialog backdrop keeps one literal, with a comment, because older browsers don't pass variables into `::backdrop`. |
| Font sizes in px ignore the visitor's own browser text size. | All sizes are now rem. They look identical at the default size and grow when a visitor asks for bigger text. |
| `100vh` on the password page jumps on phones as the address bar hides. | `100dvh`, with a `100vh` fallback. |
| The nav underline animated `width`, a layout property. | Animates `transform` instead: smoother, and mirrored in RTL. |
| Search and option changes started a new request without cancelling the old one. | `AbortController` cancels outdated requests. |
| A search server error (busy or offline) showed "No finds just yet", as if you had no products. | Now it shows nothing misleading and keeps "See all results" one tap away. |
| `!important` | The remaining ones are reduced motion, high contrast, Pashto letter-spacing, error borders and the loading spinner. Each has a reason written next to it. |
| JavaScript written in older style (`var`, `forEach`, `.then`). | Not rewritten on purpose. It works in every browser, and rewriting 540 lines without a live store test would add risk for no visible gain. |

## 4. Checks run (on copies of the pages built from the theme's real CSS and JS)

- Pixel comparison against v11 on 9 pages × 3 screen sizes. The only changes are the category numbers (all sizes) and the phone chip fade. Everything else is pixel-identical.
- Contrast, tap targets, headings and labels: same results as v11, with only the 3 known decorative or hidden items flagged.
- 320px reflow, text spacing and high-contrast mode: no findings.
- Keyboard: focus ring on every stop; Escape closes menus.
- `node --check` on theme.js: OK.
