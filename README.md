# Lai Ming Long, Leo — Personal Webpage

A single-page personal site for **Lai Ming Long (Leo)** — Data Science and Mathematics
graduate from HKUST. Built as one self-contained `index.html` with no build step, no
dependencies, and no JavaScript framework.

---

## Overview

- **Type:** Static personal site (single page)
- **Stack:** Plain HTML5, CSS3, vanilla JavaScript
- **Dependencies:** None (fonts loaded from Google Fonts, with system fallbacks)
- **Entry point:** `index.html`
- **Design intent:** Clean academic presentation with a restrained technical edge —
  deep navy hero, indigo/cyan accents, card-based sections, and gentle scroll reveals.

The page was originally designed with a full anchor nav and hero call-to-action buttons.
These were intentionally removed so the site can grow into **multiple subpages** — the
header is now reduced to the brand mark, leaving room for a subpage nav to be added later.

---

## Proposed subpage: Click Toys (`click-toys.html`)

> **Status:** Proposal — not yet implemented. Nothing on the live site changes until the
> checklist at the end of this section is completed.

### Goal

Add a second self-contained page at `click-toys.html` (served as
`https://leosuper1234.github.io/click-toys.html`) that scatters small, playful click
interactions around the page instead of presenting them in a tidy grid. The page should
feel like a natural part of the existing site — same fonts, colour tokens, dark hero, card
surfaces, spacing, sticky nav, reveal animation, and footer — while the content is
deliberately lighter: **no goal, no score, no point**.

The homepage stays as it is, apart from filling its existing blank nav area with the brand
mark and a **More** menu containing **Click Toys**. There is no build step, no framework, no
backend, no third-party script, and no new dependency.

### Page shape and visual language

- **File:** `click-toys.html` at the repository root. All CSS and vanilla JavaScript live in
  that file, matching the structure of `index.html`.
- **Navigation — the "More" dropdown:** fill the blank right-hand side of the sticky nav with
  the existing `.brand` mark ("LM") on the left and a **More ▾** pull-down menu on the right.
  The brand links back to `index.html`; the More menu lists **Home** and **Click Toys** on
  both pages, with the current page marked `aria-current="page"`. Build it as a real
  disclosure (native `<details>`/`<summary>` or an equivalent button with `aria-expanded`)
  that opens by click, tap, Enter, or Space, closes on Escape or an outside click, and never
  depends on hover. The brand and More control stay visible at mobile widths; the menu opens
  inward so it cannot be clipped by the viewport. The homepage's otherwise empty nav gains
  only this mark and menu.
- **Hero:** reuse the existing hero treatment. Suggested copy:
  - Eyebrow: `Playground · Small interactive things`
  - Heading: `Things that go click.` (with the final word in the existing gradient accent)
  - Lead: `A drawer of tiny click toys. No goal, no score, no point — poke around, then head back.`
  - Three compact stats in place of the homepage stats: `11 toys`, `0 scores`, `0 autoplay`.
- **Scattered toy field:** after the hero, all eleven toys live in one spacious **toy field**
  with a faint pinboard/dot-grid backdrop. Each toy keeps the existing card look — a title,
  a one-line instruction, a bounded **stage** where the toy happens, and, where useful, a
  small status line — but the cards are placed at **random positions** rather than in a
  grid. Each card is roughly 300–360 px wide. The field is tall enough to hold every card
  with at least a 24 px gap between cards and stays inside its own bounds, so no toy can
  land on the nav, hero copy, footer, or another toy. Positions and card order are re-rolled
  on every page load; the content never changes.
- **Random layout rules:** on wide screens the positions are a true scatter, worked out in
  JavaScript and then written into the page, so the cards remain normal document elements.
  Reading and tab order follow the final visual order (top to bottom, then left to right),
  not the order the toys are defined in. On narrow screens the cards become a single-column
  stack in shuffled order with a small random left/right offset, which keeps the page usable
  without turning a phone screen into a sparse, overlapping board. The layout is recalculated
  on resize without reshuffling while a toy has focus, and without horizontal overflow. If
  JavaScript is unavailable, the toys simply fall back to a readable single-column list.
- **Card contents:** each card contains its title, one-line instruction, interactive stage,
  and, where useful, a concise status line. Status messages are announced politely to
  assistive technology; particle animations themselves are hidden from screen readers.
- **Footer:** the same footer as the homepage, with the current year and the same line about
  the site.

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
| 11 | **Cookie clicker (no score)** | A big cookie button: each click takes a theatrical "bite" — a brief squash, a bite-shaped notch, and a few falling crumbs — then the cookie quietly restocks. | Deliberately has **no counter, no upgrades, no multiplier, and no progress stored**. A short "Nom." status appears, and bites are throttled so the animation stays readable. Reduced motion swaps the bite motion for a quick colour change. Keyboard activation works. |

### Shared behaviour and safeguards

- **No autoplay:** no audio, video, or motion plays on load. The sound setting always starts
  off; all other toys wait for a click, tap, or pointer movement inside their own stage.
- **Scoped pointer effects:** the trail and follower live inside their stages rather than
  taking over the whole page. This keeps navigation, text selection, and other cards
  undisturbed.
- **Reduced motion:** when `prefers-reduced-motion: reduce` is set, cursor effects are
  disabled, the runaway button stays put, confetti and ripples stop travelling, and wobbles
  become static highlights. Every toy remains usable, and cards say why an effect is paused.
- **Keyboard and touch:** every toy except the two decorative pointer effects can be operated
  with a keyboard. The definition and links have keyboard equivalents where double-click or
  hover would otherwise be required. Touch targets are at least 44 × 44 px, and no toy depends
  on hover alone.
- **Performance:** one shared animation loop drives transient effects, particles use
  `transform`/`opacity`, live elements are capped and removed after use, and effects pause
  when the tab is hidden. Nothing may cause horizontal scrolling or overlap the nav.
- **Stable randomness:** positions are computed once per page load and clamped to the toy
  field. Cards never overlap, never move while being used, and never re-roll on scroll. A
  resize repositions cards within the field but does not reshuffle them underneath a focused
  toy. If a card's height changes, its position is adjusted so it does not collide with its
  neighbours.
- **Privacy:** the only stored value is the click-counter total in `localStorage`. No network
  requests are added, and no data leaves the browser.

### Verification with assay-ui

The changed pages are checked with **[assay-ui](https://pypi.org/project/assay-ui/)** (the
PyPI package; its command is `assay`). It serves each page locally, opens it in a real
browser, uses every control it finds, and reports any place where the page contradicts
itself. A clean run is the pass/fail gate for "does not break"; visual polish is not judged
from screenshots.

After the final edit, run one page at a time:

```bash
assay ./index.html --one-line
assay ./click-toys.html --one-line
```

- Plain runs only. **Do not pass `--report`**, because that writes an HTML report with
  screenshots; no screenshot-based checking is required or wanted.
- Both commands must exit cleanly with no flagged checks. If either one flags something, fix
  it, rerun after the edit, and repeat until clean.
- Paste each run's one-line result verbatim when the implementation is reported, and record
  the result beside the status below. The tool checks one page per run, so both pages are
  checked separately.
- assay cannot judge intent (for example, whether a random scatter looks pleasant). The
  layout invariants above — all cards inside the field, no overlaps, correct reading order —
  are enforced in the layout code rather than by screenshots.

### Out of scope

- Changing any CV content, sections, or contact details on the homepage.
- A build system, framework, backend, accounts, leaderboards, achievements, or cookie-clicker
  economy/score.
- Autoplaying sound, persistent sound preference across reloads, or external media assets.
- A site-wide command palette, theme switcher, or other subpages.
- A screenshot-based review, a committed HTML report, or visual-regression tooling.

### Decisions taken in this proposal

- The page filename/URL is `click-toys.html`.
- Both pages use the same nav: the brand mark links home, and a click-to-open **More**
  dropdown lists **Home** and **Click Toys** in the same tab. The dropdown replaces the
  earlier single-link idea and stays available on mobile.
- Toys are scattered randomly inside a dedicated toy field on every page load, rather than
  over the hero, nav, or footer. Wide screens get a true scatter; narrow screens get a
  shuffled, slightly offset single-column stack. There is no manual reshuffle button.
- The click counter persists locally; the sound preference does not, so sound is always off
  after a reload.
- Cursor effects are confined to their own cards rather than applied site-wide.
- Page checks use assay-ui's plain one-line mode only; no screenshots are taken.

These are easy to change before implementation if a different trade-off is preferred.

### Implementation order

1. Create `click-toys.html` with the shared tokens, hero, toy field, and footer. Build the
   shared nav with the More dropdown on both pages, including opening the homepage's blank
   nav area and keeping the dropdown usable on mobile.
2. Add the scatter-layout controller: collision-free random placement on wide screens,
   shuffled offset stack on narrow screens, visual-order sequencing, and resize handling.
3. Add shared helpers: reduced-motion and fine-pointer checks, a single animation loop, status
   announcements, and the opt-in sound controller.
4. Build the eleven toys, starting with the self-contained buttons, counter, and cookie
   before the pointer-driven effects.
5. Check keyboard operation, touch behaviour, reduced motion, resizing, and cleanup of
   event listeners and animation nodes.
6. Run `assay` on `index.html` and `click-toys.html`, fix anything flagged, update the README
   status (including the verbatim assay results), and add the page to the overview above.

### Acceptance checklist

- [ ] `click-toys.html` exists and loads with no console errors.
- [ ] All eleven toys work as described on mouse, touch, and keyboard where applicable.
- [ ] On each page load the toys are placed at new random positions inside the toy field:
  non-overlapping, fully inside the field, with visual and tab order matching top-to-bottom,
  left-to-right reading order. On narrow screens they form a shuffled, slightly offset
  single-column stack. Resizing causes no overlap or horizontal scrolling.
- [ ] Both pages have the brand mark and a working **More ▾** pull-down menu containing
  **Home** and **Click Toys** in the same tab. The menu opens by click/tap/Enter/Space,
  closes on Escape/outside click, marks the current page, and stays usable and unclipped on
  mobile.
- [ ] The subpage matches the homepage's fonts, tokens, nav, card language, reveals, and
  footer.
- [ ] Sound is off by default, starts only after the toggle is enabled, and is off again
  after a reload.
- [ ] Reduced-motion and coarse-pointer behaviour matches the safeguards above.
- [ ] Only the click counter writes to `localStorage`; the page makes no new network requests.
- [ ] `assay ./index.html --one-line` and `assay ./click-toys.html --one-line` both exit
  cleanly with no flagged checks. Both runs are plain runs with no `--report` and no
  screenshots, and their one-line results are recorded verbatim in this README.
- [ ] The README status is changed from "Proposal" to "Implemented".
