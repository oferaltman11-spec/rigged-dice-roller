# Pipshift – Rigged Dice Roller (slug: `dice`)

A polished online dice roller (1–6 dice; d4, d6, d8, d10, d12, d20) with CSS-3D d6 cubes, 2.5D polyhedral dice,
WebAudio rattle, totals, doubles/combos, hold-a-die, roll history and full screen. Fair by default
(`crypto.getRandomValues` with rejection sampling).

**Paid secret mode: "Loaded Mode"** (paywall model A, subscription). Static site, no build step, no framework.

Live URL (planned): https://oferaltman11-spec.github.io/rigged-dice-roller/ — all internal links are relative,
so it also works at a domain root later. To move to a custom domain, search-replace
`https://oferaltman11-spec.github.io/rigged-dice-roller` (canonical, og, JSON-LD, sitemap, robots, privacy/terms canonicals).

## Config (top of the main `<script>` in index.html)
```js
const SITE = 'dice';
const API = 'https://wheel-access.riggewheel.workers.dev';
const LINKS = { intro: 'TODO_STRIPE_INTRO', sub: 'TODO_STRIPE_SUB', lifetime: 'TODO_STRIPE_LIFETIME' };
```
**The same `LINKS` block also lives in `pricing/index.html`** (that's where the checkout buttons are) — fill in both.
While a link starts with `TODO`, clicking it shows a "Checkout opens soon" toast.
Stripe success URL for all three payment links: `https://oferaltman11-spec.github.io/rigged-dice-roller/?session_id={CHECKOUT_SESSION_ID}`.

## How Loaded Mode works
- Free: everything works, including setting results, but a red "Preview: next roll set to…" tag shows, the
  history row gets a SET tag, and the page/tab say "Rigged Dice Roller".
- Paid (localStorage `dice_access` = {email, checked}): no tag ever. Shift+S (desktop) or long-press the logo
  ~0.7 s (phone) toggles stealth: header button, Plans link, tagline, help text and SEO content hide; H1 and tab
  title become "Dice Roller". Stealth state persists.
- Desktop entry: type digits before rolling (`66` or `6 6`; for d10+ separate with space/comma: `20 15`; `0` = 10 on d10),
  `t7` = force a total, Backspace edits, Esc clears, Enter/R/click rolls.
- Phone entry: long-press the Total ~0.5 s (arms silently, light haptic on Android), then the tray is an invisible
  3×3 keypad (1 2 3 / 4 5 6 / 7 8 9), one tap per die (the tapped die does a tiny wobble). For d10/d12/d20 the
  long-press focuses an invisible numeric field instead (type `20.15`, Done).
- Held dice keep their value; set values apply to the un-held dice in order.
- `?mockpay=1` treats this visitor as paid (testing). `?unlock=1` opens the unlock modal.

## Deploy
Push the folder contents to the repo root and enable GitHub Pages. `_qa/` is git-ignored (QA screenshots).
