# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commits

- **No AI attribution in commits, ever** (Adam, 2026-09-22). No `Co-Authored-By:` line for Claude, no `Claude-Session:` line, no "Generated with Claude Code". This overrides any tool default. Commit as `Adam Szymanski <me@adamszymanski.xyz>`.
- **One commit in the public repo, always** (Adam, 2026-12-30). This repo is public, so its history stays a single commit: fold new work into it, never stack commits on top.

## Project

Adam Szymański's personal site — a static site deployed to GitHub Pages at `adamszymanski.xyz` (see `CNAME`). No build step, no package manager, no tests.

The design system: a single grotesque, three page themes that cross-fade, a media plate that holds still while the picture inside it changes, and a 325 / 248 / 556 content grid on the document pages. Measurements in `style.css` are deliberate, so when in doubt, treat them as fixed rather than inventing a new number.

Two things worth knowing about the design intent:

- **Typeface** — **Plus Jakarta Sans** (Google Fonts), picked by rendering candidates against the headline: circular bowls, double-story `a`, straight-tail `y`, weight 300 available. One family for everything; there is no second face.
- **The media plate never moves.** Its geometry — solved once from the tallest beat's copy and the viewport, then written back as fixed CSS custom properties — is identical on every beat; only the picture inside it changes, by an inner vertical slide clipped to the plate's own edges. This is a requirement, not an oversight.

## Pages

- `index.html` — the **beat experience**. The page does not scroll. Seven beats (`.copy[data-beat]`) are stacked at one origin over a single fixed media plate, and each beat's copy rises into place with a staggered reveal rather than sliding; a section list on the left doubles as the progress indicator; the theme recolours per beat. The beats are who I am · what I build · why it matters · where it goes · **the problems** · **the work** · compare notes; the problems beat is the entry point to `/problems/`, and the work beat is the 10bips beat: it says what 10bips does, names Touchmarket and Blueprints as what came before, carries the three wordmarks (10bips first) and is the entry point to `/work/`. Nothing in `app.js` or `style.css` counts the beats — the controller derives everything from the DOM — so a beat is added or removed by adding or removing one entry in each of the three stacks (section list, `.copies`, `.media`), in the same order.
- `work/index.html` — projects, laid out on a `/work` grid: a 325px label column, a 248px gutter, a 556px measure. Intro, full-bleed hero, then one `.project-row` per project, in this order: 10bips, Touchmarket, Blueprints, Open Problems, TCM, Varp.
- `problems/index.html` + ten `problems/*.html` — the open-problems index and detail pages. Long-form documents on the same grid: `h2` in the label column, prose in the measure column. Each detail page runs Simple, Moderate, Technical, Where I would start, What counts as a result, Sources, Related. The papers and numbers a page leans on are linked under Sources or cited inline by arXiv number. A title or fact also lives in the page's `<title>`, its meta description and og tags, its card on the index and the Related and next/previous links on other pages, so change them together. The index says once what "I have not found" means (looked, came up empty); do not claim "nobody has".
- `links/index.html` — the link page shared by hand from stories and bios: `;)`, a photo, then 10bips on X, Adam on X and the site. Bare labels, no taglines (Adam, 2026-12-22). Unlisted and `noindex`; nothing on the site links to it. Its styles sit in the page itself, on the `blue` theme's tokens, and it runs no script.
- `style.css` — the whole design system, in numbered sections (tokens, reset, themes, backdrop, chrome, stage, media, no-JS, documents, work, responsive).
- `app.js` — the beat controller, only used by `index.html`.

## The beat experience

`app.js` keeps one number: the current beat index. Everything else is derived from it.

Each `.media-beat` is parked by one rule — **before the current beat sits one screen up (`is-past`), after it sits one screen down (`is-future`)** — which gives both directions of travel without branching. `.copy` doesn't use that rule: instead of sliding a full screen height, a beat's copy holds its position and only its own children (headline, sub-line, CTA row) rise into place, since a full-screen slide would fight the picture it's standing on. `.copy` only ever toggles `is-current` (visible, interactive) and, briefly while it exits, `is-leaving` (visible, not interactive).

- **Media**: the plate wipes with an inner `transform: translate3d()` slide, clipped by the plate window's `overflow: hidden`, over `--dur-plate` (1.05s) on `--easing-plate`: past slides out toward the top, future slides in from the bottom. Its dimming is per theme — `--plate-op` (0.30 dark / 0.15 blue / 0.13 light) — because the same alpha reads far heavier on white than on black.
- **Copy**: `app.js`'s `revealIn`/`revealOut` set each child's `opacity`/`transform`/`clip-path` directly and stagger them 90ms apart on entry (headline first), 40ms apart in reverse on exit — there's no single CSS transition to point to, so the timings live only in `app.js`, not in `style.css`.
- **The plate's geometry** (`--plate-top/left/w/h` and `--copy-top`) is solved by `app.js`'s `solvePlate()`, not hand-set: it measures the tallest beat's rendered copy, locks the plate to the clips' own 484:280 aspect, and centres it in the band above the footer (sized so the closing beat's footer never overlaps it). It re-solves on resize (debounced) and once the webfont replaces the fallback face, since that changes the copy's own metrics.
- **Three layouts.** `app.js` and `style.css` agree on them through the same media queries (`landscapeQuery`, `stackedQuery`, and the compact block's `@media` list): **landscape** is any screen 500px tall or less on its side (`(orientation: landscape) and (max-height: 500px)`); **stacked** is a phone or an upright tablet (`(max-width: 760px), (orientation: portrait) and (max-width: 1024px)`); everything else is the **desktop** plate. Landscape and stacked share the compact chrome (progress bar, current beat's name, Next cue, compact footer, no step controls) from one `@media` block; a later landscape block moves the picture.
- **Landscape: the picture beside the copy.** `solveLandscapePlate()` gives the plate the screen's full height at 484:280, flush right (cut only where that is wider than the screen), dimmed by `--plate-op` as on a desktop, its left edge faded into the page over 120px; the copy stands over its left side under the section name. A phone on its side has no height to stack in: before this, 667x375 ran the stacked layout into the picture and 844x390 ran the desktop plate off the screen.
- **Stacked: the copy does not sit on the picture.** `solvePhonePlate()` puts the copy under the section list and the plate in a full-bleed band at the clip's own 484:280, anchored to the bottom of the screen, undimmed (`.media-plate { opacity: 1 }` in the compact block). The stage is always exactly one screen tall: an earlier 760px pin for short phones left the closing footer below the screen and let a shared `/#section` link scroll the layout. Short phones (≤700px, and ≤620px) bring the type and the chrome up instead; tall phones (≥820px) grow the headline into the spare height; upright tablets take this layout at 40px insets and a larger type. A tall-box plate at that width cropped the clip to a sliver and magnified it. Where the tallest beat's copy and a full band don't both fit (a short phone), the band keeps its size and runs up under the end of the copy, and its top fades into the page by `--plate-fade`, a mask height the solver sets; it is 0, a hard edge, wherever there is no overlap. In the compact layouts the section list names only the current beat, under a `.progress` bar that `app.js` builds from the section list: one segment per beat, past and current solid, the rest dim, each a 40px-tall tap target that jumps straight to its beat; future segments sit at 43% opacity, the floor for 3:1. It never fills on a timer, since the visitor sets the pace, not a clock. The next beat is named over the bottom of the band by `.next-beat` ("Next", the name, `↓`) on a fade of page colour; a tap steps forward. It hangs off the band's bottom edge (`--plate-top` + `--plate-h`), not the stage's, crossfades to the new name on each step, and fades out on the closing beat, where the footer takes the corner. Both read their names off the section list, so they count nothing either. The stage footer drops its link groups on a phone, since the closing beat already lists them as buttons; on that beat it stands on the bottom of the band, in the page colour, faded in across its top padding so the picture dissolves under the text. (An earlier version reserved the footer's height under the band on every beat, which left an empty strip under the picture on all the other beats.)
- The theme comes from `data-theme` on the active `.copy`, applied to `.page`.
- The footer is absolutely positioned and only fades in on the closing beat (`data-ending`), so the stage stays exactly one viewport tall and nothing ever scrolls.

Input: wheel, arrow/page/space/home/end keys, touch swipe, the section list, and the focus-only step buttons. Deep links work via each beat's `id` (`/#contact`). Input handling is unchanged by any of the above — it only calls `step()`/`go()`.

**One wheel gesture moves one beat.** A trackpad keeps sending a decaying tail of deltas for up to a second after the fingers lift, and accumulating those re-triggered the moment the slide unlocked, so a single flick carried the page two beats. A gesture is now disarmed once it has stepped, and re-arms only when the wheel falls quiet (`WHEEL_QUIET_MS`) or when a delta comes back within `WHEEL_REARM_RATIO` of the gesture's peak — a decaying tail never does, a fresh push or a steady mouse wheel does, so a continuous wheel still advances, paced by the slide. `WHEEL_THRESHOLD` (90, about one firm notch) is what a gesture must clear at all, so a nudge does nothing. `wheelDelta()` normalises line- and page-mode wheels, which would otherwise never reach the threshold.

`app.js` adds `js` to `<html>`. Without it the stage collapses into an ordinary scrolling document (`html:not(.js)` block in `style.css`) — keep that working.

If you change `--dur-plate`, change `PLATE_MS` in `app.js` to match — it's how long a departing beat's clip keeps playing while it slides out of the window. The copy reveal's several durations (0.86s/0.62s enter, 0.42s/0.34s exit) and its two easings only exist as `app.js` constants (`ENTER_EASE`/`EXIT_EASE`); there's no CSS token for them to drift out of sync with.

## The clip slot

`assets/media/beat-{1..6}.mp4` (1560×902), each with a `.webp` poster of its first frame. **Seven beats, six files**: the problems beat replays `beat-2` (ocean currents), three beats away from the one that shows it first, so nothing repeats next to itself; because it is the same `src`, the second plate costs no extra download. A seventh cut would replace it. **Resolution is
set by the plate, not the old cut**: the plate reaches 1040 CSS px, 2080
device px on Retina, and a clip with less real detail than that reads as
480p however large its frame is — upscaling a small cut does not help. Recut
from the sources in `assets/SOURCES.md`, never from the files here. The plate
always plays the clip at its 484:280 aspect —
`solvePlate()` (see "The beat experience" above) locks the plate to that ratio
so nothing is ever cropped, whatever size it solves to. `beat-{1..6}-small.mp4`
and their posters are still in the repo from an earlier two-frame layout but
are no longer referenced by `index.html`.

**Phones get a lighter cut.** `beat-{1..6}-m.mp4` are the same clips at 1170×676
(H.264, about 40% smaller), downscaled from the 1560×902 files, so recut them
whenever a plate clip is recut. `app.js` swaps them in before anything loads when
the device's short side is 600px or less (judged by `screen`, not the window, so
turning the phone never swaps a clip mid-play). A phone band is at most about
430 CSS px wide, which 1170 covers at 3x.

These are `<video muted loop playsinline>`, not GIFs. **That is measured, not a
preference**: the same six clips as GIF ran 4–7 MB *each* at 484×280, because
real footage has no flat runs for LZW to collapse. The MP4s are 2.2–3.9 MB at 1560×902 and
run 24 fps instead of 12.

`app.js` plays only the beat on screen and pauses the rest, and primes the two
neighbours' `preload`. Everything past the neighbours stays at `preload="none"`;
beat 1 is `preload="none"` in the HTML too, so a phone has fetched nothing
before the swap (`app.js` plays it straight away). Posters past beat 1 sit in `data-poster` and are set only when their
beat is on screen or next to it.
**The clips play under `prefers-reduced-motion` too**: they are slow ambient
footage, and a page of frozen first frames read as broken (it did, on a phone
and a Mac that both had Reduce Motion on). Reduced motion still turns off the
motion the page makes itself: the plate's slide and the copy's rise. Where the
browser refuses autoplay outright (iOS in Low Power Mode), `play()` is retried
on the visitor's first touch or key.

To recut a beat: crop to 484:280, scale to 1560×902, and give it a crossfade
loop so the cycle has no seam — the tail is dissolved over the head, which for
water, cloud and drifting ice is invisible. `assets/SOURCES.md` records what
each clip is, where it came from and its licence. The masters are not in the
repo.

To use one clip across every beat, point all six `.media-plate` sources at the
same file — the plate position is identical either way.

## Other assets

- `assets/editorial/` — seven WebP stills for the `/work/` hero and project rows. They are **full-resolution public-domain photographs**, not frames pulled from the beat clips; an earlier pass did that and the hero was visibly soft, because a 2x display wants 2720×896 there and a compressed 1920-wide video frame cannot carry it. Each file is served at or under its native resolution: hero 2720×896, rows 1112×594. Subjects echo the beat loops so the two pages read as one set. See `assets/SOURCES.md`.
- `assets/signature.webp` — the logo. Inverted to white on the dark theme via `filter: var(--sig)`; rendered as-is on blue and light.
- `assets/logos/` — five wordmarks: `10bips.svg` (116×40, bars plus wordmark), `blueprints.svg` (304×50, mark plus wordmark), `touchmarket.svg` (114×16, wordmark only), `tcm.png` (640×315, boxed logotype) and `varp.png` (710×189, wordmark with a glyph for its `A`). TCM's and Varp's were exported from their own repos and flattened to one ink — see `assets/SOURCES.md` for what changed and why.

  `10bips.svg` is built to the 10bips brand spec (four bars 2×19 with 4px gaps, one tall bar 3×33, bottoms aligned, then the wordmark at 25px with a 14px gap, baseline on the bars' floor). Its wordmark is **outlined to paths** from Newsreader 500, because this site does not load Newsreader and an SVG used as an `<img>` cannot load a web font. **It is one ink here.** The brand's own lockup paints the tall bar oxblood `#8C2319`; on this site the bar takes the same ink as the rest, so the mark matches the other four and can go through `filter: var(--sig)` like them. Do not bring the oxblood bar back while the mark still takes that filter: inverted, it turns teal.

  On `/work/` each **named project** shows its wordmark in place of the text `h2` (`.project-mark`); Open Problems, having none, keeps the heading. The home page's work beat shows four marks in one row (`.work-marks`): Nijinn, 10bips, Touchmarket, Blueprints. `nijinn.svg` (87.7×36) is Nijinn's header logo from nijinn.io (a green tile with white `iji`, the `n`s outside it), redrawn for one ink: the tile is the ink and `iji` is cut out of it (even-odd, one path), so the filter can invert it. In their logo the outer `n`s run into the tile's sides; flattened to one ink they fused with it and the row read `r[iji]hn`, so here the `n`s stand clear of the tile (a gap of 2 in its 36-unit height) and all the letters are redrawn cleanly on the traced proportions: x-height 10.7 to 25.7, stems 3.9. Nijinn is the current work (Predictive Labs); it appears only in this row (Adam, 2026-11-27).

  **Sizing rule: match cap height, not box height.** The five marks are built differently, so a common `height` makes their lettering look different sizes. They are sized instead so their letters match each other and the 24px `h2` beside them — 40 / 26 / 30 / 42 / 30 px on `/work/` for 10bips / Touchmarket / Blueprints / TCM / Varp, and 35 / 22 / 26 px on the work beat, with Nijinn at 30 px (24 and 21 at the two smaller breakpoints), where its dots stand about as tall as Blueprints' capitals. Its letters sit high in its box, above the tile's foot, so `.mark-nijinn` is moved down by `translateY(11%)` to put them on the row's baseline. 10bips at 40px is its brand spec at 1:1, so its bars land on whole pixels there. TCM's frame therefore stands taller than the rest; that is the mark, not a mistake. Every heading box in that column is `--mark-box` (42px, the tallest mark) so a logo row and a text row put their `learn-more` on the same line. All five take `filter: var(--sig)`, so they invert wherever the theme is dark.
- `assets/favicon/`, `assets/og/` — referenced from every `<head>`. Keep the SEO/OG block intact when editing a page.

## Design system reference

Themes (`.page[data-theme]`): `dark` #000/#fff, `blue` #deebf3/#000, `light` #fff/#000. Document pages are always `light`.

Type: beat copy 58/300/1.08/-0.018em at desktop (scales down at each breakpoint — see `--copy-fs`/`--copy-lh`/`--copy-ls` in `style.css`, down to 1.1 line-height on a phone) · beat sub 19/400/1.4 · doc h1 38/300/1.3 · standfirst and lede 24/400/1.3 · h2 24/400/1.4 · body 16/400/1.6 · chrome and labels 12/400/-0.02em · section list 16/400.

Grey text (`--dim`) is `#66747c` on light and `#5e6b72` on blue, where `#66747c` was 3.97:1; the inactive beat-list items are 55% opacity, the lowest that keeps clickable text at 4.5:1 on every theme. Colour beyond the themes: `#66747c` muted, `#acb6bc` secondary, `#d7e4eb` highlight, `#b7ccd9` highlight hover, `#9bafbb` media placeholder.

Tap targets are 44px tall wherever a finger lands (logo, header links, footer links, the work-beat wordmarks, the contact buttons on touch layouts), built from padding with matching negative margins so no layout moves. Headlines are `text-wrap: balance`, so none ends on one word; sub-lines are `pretty`.

Emphasis is a **background block**, never italic or a colour change: `.mark` in beat copy, and the hover on a link in beat sub-copy. Both use `box-decoration-break: clone` so they wrap cleanly. Document prose (`/problems/`) does not use it — an `em` version existed on every problem title (`.doc .ptitle em`, and `.doc .card-title em` on the index cards) and read as noise on a handful of large, short words; it was removed rather than restyled. If it comes back for running prose, wire it through `--mark-band-h`/`--mark-band-y` the same way `.mark` does.

The block is painted as a **band of a set height** (`--mark-band-h` / `--mark-band-y`), not as a plain `background`. An inline background fills the font's *content area*, which is 1.271em in Plus Jakarta Sans — taller than the beat copy's line-height, so the bands on consecutive lines would otherwise overlap. The band matches the beat copy's line-height exactly, which is the most it can take before overlapping again and the only value that leaves no seam, so a mark running over several lines reads as one continuous block rather than as stripes: **1.08em**, since the beat copy is 1.08 at desktop and medium widths, reverting to **1.1em** at the 760px breakpoint alongside `--copy-lh`. Offset 0.221em from the top of the content area regardless — that offset comes from font metrics, not line-height. Being in `em` it holds across every breakpoint; document copy is set looser than its line-height assumes, so there the same band leaves a gap. If you change the beat copy's line-height, change `--mark-band-h` with it at the same breakpoint. The colour goes through `--mark-paint`, registered with `@property` so a hover can still transition it; `.doc .result` is a block, not inline emphasis, and keeps a full background.

Breakpoints: the three layouts above; 1800 × 900 (very large screens scale the copy and so the plate); 1200 (stage tightens), 1190 (document grid narrows), 1000 (footer reflows), 760/767 (single column), 700 and 620 tall for short phones, 820 tall for tall phones, a coarse-pointer landscape query that grows the beat list's rows to a finger's height on a tablet, and a height-only `(min-width: 761px) and (max-height: 700px)` query that scales the beat copy down for a short desktop or laptop window, independent of its width — the plate needs the room back regardless of how wide the window is.

## Local preview

Open a file directly, or serve the directory: `python3 -m http.server 8000`. Serving is better — every path is absolute (`/style.css`, `/assets/...`).

To eyeball mobile without a device, load the page inside a 390px-wide `<iframe>` (an iframe's width is the viewport for its media queries) — the OS Chrome window has a minimum width that won't shrink below the 760px breakpoint. Check a phone on its side too (667x375, 844x390): it is the landscape layout, not the stacked one.

Note for browser automation: the Chrome extension's scroll action does not dispatch `wheel` events, so it cannot drive the beats. Use the keyboard, click the section list, or dispatch a real `WheelEvent`.

## Deployment

Pushing to the default branch publishes via GitHub Pages. There is no CI.
