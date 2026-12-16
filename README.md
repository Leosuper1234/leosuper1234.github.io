# Lai Ming Long, Leo — Personal Webpage

A two-page personal site for **Lai Ming Long (Leo)** — Data Science and Mathematics
graduate from HKUST. Built as two self-contained HTML files, `index.html` and
`click-toys.html`, with no build step, no dependencies, and no JavaScript framework.

---

## Overview

- **Type:** Static personal site (two pages)
- **Stack:** Plain HTML5, CSS3, vanilla JavaScript
- **Dependencies:** None (fonts loaded from Google Fonts, with system fallbacks)
- **Entry points:** `index.html` (homepage) and `click-toys.html` (interactive playground)
- **Design intent:** Clean academic presentation with a restrained technical edge —
  deep navy hero, indigo/cyan accents, card-based sections, and gentle scroll reveals.
- **Subpage:** Eleven small click toys scattered randomly across one field, sharing the
  homepage's fonts, colours, nav, cards, reveals, and footer.

The page was originally designed with a full anchor nav and hero call-to-action buttons.
These were intentionally removed so the site could grow into **multiple subpages**. The
header now carries the brand mark, a click-to-open **More** menu with **Home** and
**Click Toys**, and the homepage itself is unchanged apart from that nav.

---

## Click Toys page (`click-toys.html`)

> **Status:** Fully implemented and finalized. The page is available at
> `https://leosuper1234.github.io/click-toys.html`.

### Description

The second self-contained page, `click-toys.html` (served as
`https://leosuper1234.github.io/click-toys.html`), scatters small, playful click
interactions around the page instead of presenting them in a tidy grid. The page feels
like a natural part of the existing site — same fonts, colour tokens, dark hero, card
surfaces, spacing, sticky nav, reveal animation, and footer — while the content is
deliberately lighter: **no goal, no score, no point**.

The homepage stays as it is, apart from filling its existing blank nav area with the brand
mark and a **More** menu containing **Home** and **Click Toys**. There is no build step, no
framework, no backend, no third-party script, and no new dependency.


### The toys

| # | Toy | What it does | Rules and edge cases |
|---|-----|--------------|----------------------|
| 1 | **Confetti click** | A prominent button throws a small burst of gradient confetti from the click point (or from the button centre when activated by keyboard). | Burst is capped at roughly 30 particles, uses `transform` and `opacity` only, and removes its nodes when finished. Rapid clicks are throttled. With reduced motion, the burst is replaced by a brief static highlight. |
| 2 | **Cursor trail** | A bounded stage where moving a mouse or pen leaves a short trail of fading dots behind the pointer. | Only runs on fine, hovering pointers, so touch devices see a short "needs a mouse" note instead. At most 24 trail dots are alive at once. Disabled when reduced motion is requested. Purely decorative and does not block clicks. |
| 3 | **Do-not-click button** | A large, clearly labelled "DO NOT CLICK" button. Each click makes it wobble, counts the click as a "warning ignored", and serves the next deadpan message. | Purely harmless: no navigation, no real penalty, no storage. After five messages the copy loops. A small reset returns it to its opening state. Reduced motion swaps the wobble for a quick colour flash. Keyboard activation works. |
| 4 | **Wobble links** | Three ordinary-looking links — About, Experience, and Publications — that jiggle when hovered or focused. | These are real links to `index.html#about`, `index.html#experience`, and `index.html#publications`, not `href="#"` placeholders. Hover is not required: keyboard focus triggers the same wobble. With reduced motion, only the underline/colour highlight changes. |
| 5 | **Click counter** | A big "+1" button with a large count and a reset control. | Counts only presses of its own button. The value persists locally under one `localStorage` key (`clickToys.counter`); if storage is unavailable it falls back to an in-memory count. Reset clears both the display and the stored value. No server, cookies, or analytics. |
| 6 | **Fake double-click definition** | A dictionary-style entry for *double-click* with a mock pronunciation, a deadpan definition, and an example sentence. Double-clicking the headword reveals a second "definition" and stamps the card as verified. | The entry is readable and funny without interacting. Keyboard and touch users get a **Reveal second definition** button as an equivalent to the double-click. |
| 7 | **Cursor follower** | A bounded stage with a soft ring that follows the pointer with a short, eased delay and reacts when the pointer is pressed. | Distinct from the trail (one persistent ring, not a stream of dots). Runs only on fine, hovering pointers; pointer events pass straight through it. Disabled with reduced motion. |
| 8 | **Click ripple** | A ripple pad where each click sends an expanding, fading ring outward from the exact click point. | A few clicks in quick succession are allowed, with a cap on live ripples. Two small demo buttons inside the pad give keyboard users a ripple from the button centre. Reduced motion uses a brief fade with no expansion. |
| 9 | **Runaway "Click me" button** | A button that dodges a few times as the pointer approaches, then gives up and lets itself be caught. Catching it shows a short "Fine, you got me" message before it resets. | Dodges at most three times and stays entirely inside its stage — never under the nav, off-screen, or covering other cards. Keyboard focus stops the dodging so Enter/Space always works. On touch screens there is no hover chase: a tap simply catches it. Reduced motion keeps the button still. |
| 10 | **Click sound toggle** | A clearly labelled switch that turns a soft, synthesised click sound on or off for the toy buttons. | **Off on every page load** and never played automatically. Sound starts only after an explicit user gesture enables it. Generated with the Web Audio API — no audio files, no background music. The control exposes its state to assistive technology and returns to off when the page is reloaded. |
| 11 | **Cookie clicker (no score)** | A big cookie button: each click takes a theatrical "bite" — a brief squash, a bite-shaped notch, falling crumbs, and a floating "+1" — then the cookie quietly restocks. | Deliberately has **no counter, no upgrades, no multiplier, and no progress stored**; the "+1" is decorative and disappears on its own. A short "Nom." status appears, and bites are throttled so the animation stays readable. Reduced motion swaps the bite motion for a quick colour change. Keyboard activation works. |



