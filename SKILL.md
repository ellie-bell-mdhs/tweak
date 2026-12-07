---
name: tweak
description: Inject a live tweak panel into any HTML file or local dev page (slides, websites, mockups, Next.js apps). Auto-scans the page into Text / Spacing / Visuals / Page slider sections, plus an Edit mode (click to select, drag to move, double-click to edit text, resize handle) and a Remove mode. The user copies one BAKE_TWEAK_v2 block back; the agent writes it into the source and removes the panel.
---

# tweak

Drop a live controls panel into a page, let the user dial in changes and edit the page in the browser, then bake everything back into the source.

## Triggers

- `/tweak [file]` → default level (light: Page section starts collapsed)
- `/tweak light [file]` / `/tweak max [file]` → max opens every section
- `/tweak <url>` on a local dev server → **Live site mode** (below), for multi-file apps
- `tweak this` / `add tweak panel to this` (when a file is open or referenced)
- `bake tweak` / `tweak bake`, or a pasted `BAKE_TWEAK_v2` (or v1) block → apply to source + remove panel
- `tweak strip` → remove panel without baking (revert)

If no file is given, infer from context (most recently edited HTML, the page being worked on, the active slide deck).

## The panel (v2, 2026-11-06)

Cream panel, black 2px border, orange (`#e2672e`) 8px offset shadow, mono type, square orange slider thumbs. Draggable by its header. No network calls, no web fonts.

Sections only show sliders whose targets exist on the page (a section with none is hidden):

| Section | Slider id | What it scales |
|---|---|---|
| Text | `h1Size` | `h1, .display, .hero-title, .title-display` font-size |
| | `h2Size` | `h2` |
| | `h3Size` | `h3, h4` |
| | `bodySize` | `p, li, dd, td, th` + `body` |
| | `labelSize` | `small, label, figcaption, [class*=eyebrow/caption]`, and inline-only text ≤ 13px (not inside buttons) |
| Spacing | `sectionPadding` | padding of `section, header, footer, main, article, aside, [class*=section/hero/container]`, and wide blocks with ≥ 32px vertical padding |
| | `elementGap` | `row-gap` / `column-gap` of flex/grid containers |
| | `verticalMargins` | `margin-top` / `margin-bottom` wherever > 0 |
| Visuals | `visualScale` | `scale` on `img, canvas, video, picture, [role=img]`, `svg` ≥ 48px (not in buttons) |
| | `speed` | `playbackRate` of every running animation (Web Animations), plus `gsap.globalTimeline` if global |
| | `glow` + colour picker | `filter: brightness + drop-shadow` on `h1, h2, .display, .accent, [data-accent]`; picker defaults to brand blue `#314c9a` |
| | `roundness` | px border radii |
| | `saturation` | `filter: saturate()` on body's children (never body, so the fixed panel is unaffected) |
| | `background` | opacity of `.bg-layer, [data-bg], .cursor-glow` |
| Page | `quoteSize` | `blockquote, q, [class*=quote/statement/testimonial]` |
| | `statSize` | number-only leaf text ≥ 14px (`$265`, `98%`, `12k+`) |
| | `faqSize` | `summary, dt, [class*=faq] headings/buttons, [class*=question]` |
| | `buttonSize` | buttons and `a[class*=btn/button]` with text: font-size and padding |
| | `brandSize` | `[class*=brand/logo]` inside `footer` |
| | `contentWidth` | `max-width` ≥ 320px |
| | `spinSpeed` | animations named `*spin*` / `*rotat*` |

Each element is claimed by the first font category that matches, in the order quote → faq → button → footer brand → stat → h1 → h2 → h3 → label → body, so nothing is scaled twice.

### Edit tools (buttons and keys)

| Key | Button | Does |
|---|---|---|
| T | × / side tab | hide / show panel |
| E | EDIT | edit mode: click selects (orange box, tag + size label, toolbar), drag moves, double-click edits text (Enter saves, Esc cancels), corner handle resizes width, arrows nudge 1px (Shift 10px), P selects parent, Delete removes |
| X | REMOVE | remove mode: click any element to hide it |
| R | RESET | undo every slider and edit |
| C | COPY ALL | copy the `BAKE_TWEAK_v2` block to the clipboard (falls back to the Bake dialog if copy is blocked) |
| B | – | Bake dialog: shows the block, Copy, Download HTML |
| Cmd/Ctrl+Z | – | undo the last move / resize / text edit / removal |

In Edit and Remove modes the page's own clicks, links, forms and React handlers are blocked (intercepted at window capture), so the user can click a button or link to select it.

Implementation contract (keep when editing `panel.html`): all UI lives inside `<div id="tweak-ui">`, every scan and intercept skips it; page changes use inline `!important` styles and the individual `translate` / `scale` properties (never `transform`, which animation libraries own); hover/selection are overlay boxes, never classes on page elements; the script contains no literal comment-open/close tokens.

## Workflow

### Step 1 - Inject (single HTML file)

1. Read `panel.html` from this skill folder and the target file.
2. Insert the **entire contents** of `panel.html` immediately before the last `</body>`. Keep the `<!-- TWEAK:START -->` ... `<!-- TWEAK:END -->` markers.
3. For max, change `data-tweak-level="light"` to `"max"` on `#tweak-panel`.
4. Save, open in the browser (`open` on macOS).
5. Tell the user: panel is in, T toggles, E edits, X removes, C copies, paste the block back when done.

**Idempotency:** if the file already contains `<!-- TWEAK:START -->`, don't inject again; (re)open it.

### Step 2 - Bake a pasted block

```
BAKE_TWEAK_v2
{
  "mode": "page" | "slide",
  "page": { "title": "...", "path": "/sneaker" },
  "values": { "h2Size": 1.3, "statSize": 1.4, "glow": 1.4, "glowColor": "#314c9a" },
  "perSlide": { "Slide title": { "speed": 0.8 } },
  "edits": [
    { "op": "text",   "selector": "...", "tag": "h2", "text": "...", "from": "Old", "to": "New" },
    { "op": "move",   "selector": "...", "tag": "h2", "text": "...", "dx": 13, "dy": 121 },
    { "op": "resize", "selector": "...", "tag": "img", "text": "...", "fromWidth": 320, "width": 280 },
    { "op": "remove", "selector": "...", "tag": "div", "text": "..." }
  ]
}
```

Locate each target in the source by `selector` plus `text` (the selector is a DOM path, up to 5 levels, built when the change was made; in JSX match on class names and the text). Then:

- **Values** (multipliers, 1 = unchanged): scale the matching CSS rules in place per the table above, e.g. `h2Size 1.3` on `font-size: max(22px, 2.4cqw)` → `max(28.6px, 3.12cqw)`. Prefer in-place edits; fall back to one `<style id="tweak-baked">` block only when the source is computed or too dense. `speed` / `spinSpeed`: divide the matching `animation-duration`s (GSAP: scale `duration`s). `glow`: write `filter: brightness(0.7 + 0.3×glow) drop-shadow(0 0 (20×glow)px rgba(<glowColor>, min(0.4, 0.12×glow)))` with numbers worked out; `glowColor` alone is never baked. Per-slide: scope with `[data-title="..."]` or `.slide:nth-of-type(N)`.
- **text**: replace the string in the source (JSX literal, prop default, or HTML). If it comes from data or a prop, change it there and say so.
- **move**: add `translate: <dx>px <dy>px` to that element's rule (compose with an existing `translate` via `calc`). If the move is large, say a layout change (order, grid placement) may be the better fix and ask.
- **resize**: set `width: <width>px` (images: `height: auto`), or a responsive equivalent if the rule uses `cqw`/`%`.
- **remove**: delete the element from the source. If it's generated from data (a map), remove the data item or ask.

Then strip the panel (below), verify, and report what changed.

v1 blocks (`BAKE_TWEAK_v1`, old ids `titleSize`, `density`) still bake: `titleSize` = `h1Size`, `density` = padding + gap.

### Step 3 - Strip

`tweak strip [file]` removes the panel without baking (warn that unbaked changes are discarded).

### Stripping the panel (CRITICAL)

Never use a lazy regex ending in `TWEAK:END[\s\S]*?-->`; it can stop inside the panel's own script and leave orphaned code on the page. Use one of:

**A. Line-range delete:** `grep -n "<!-- TWEAK:START\|<!-- TWEAK:END" file`, then `sed -i '' "${START},${END}d" file`.

**B. Anchored regex:** `s.replace(/\n?<!--\s*TWEAK:START[\s\S]*?<!--\s*TWEAK:END\s*-->\n?/, '\n')`

**C. Edit tool** with the exact opening marker line and `<!-- TWEAK:END -->` as anchors.

**Always verify:** `grep -c "TWEAK\|tweak-panel\|tweak-script\|tweak-ui" file` must print `0`.

## Live site mode (multi-file apps: Next.js, Vite, etc.)

Use when the target is a URL on a local dev server (`/tweak http://localhost:3000/page`). Local dev servers only, never a customer-facing or deployed site. The source is never edited until bake. (Tested 2026-11-06 on a local Next.js app, in Playwright and in a Chrome tab.)

1. Copy `panel.html` into the app's static folder as `__tweak.html` (Next.js: `public/__tweak.html`). Same-origin fetch avoids CORS.
2. Open the page in a new tab of the user's Chrome via claude-in-chrome (`tabs_create_mcp`, never one of their existing tabs), since the user drags the sliders. Inject with `javascript_tool`; `innerHTML` does not run scripts, so re-create them:
   ```js
   const holder = document.createElement('div'); holder.id = 'tweak-live-root';
   holder.innerHTML = await (await fetch('/__tweak.html')).text();
   holder.querySelectorAll('script').forEach(o => { const s = document.createElement('script'); s.textContent = o.textContent; o.replaceWith(s); });
   document.body.appendChild(holder);
   ```
   The panel guards against loading twice (`window.__tweakLoaded`); reload the tab before re-injecting a new version.
   **Every tab instead (user asks for the panel in their own tabs):** claude-in-chrome only reaches its own tab group, so add a dev-only loader to the page: a client component that runs the snippet above in `useEffect` when `NODE_ENV === "development"` and `#tweak-live-root` is absent, rendered from the page file. Name it `tweak-loader.tsx` and put `TWEAK` in its first comment so the strip grep finds it. Example: `src/components/tweak-loader.tsx`. Every refresh of that page then shows the panel.
3. The user presses C and pastes the block back. Bake into the real source (component CSS, `globals.css`, Tailwind classes, JSX text) per Step 2.
4. Strip: delete `__tweak.html` (and the loader component plus its import, if used), then `grep -rl TWEAK src public` must print nothing before any commit. A reload clears the live panel.
5. Notes: React may re-render an edited node and drop a live text edit or removal in the browser; the recorded edit is still in the block. Edits to elements that only exist after interaction (an open gallery) are recorded only if made while they exist.

## Rules (do not break)

1. Keep the `<!-- TWEAK:START -->` / `<!-- TWEAK:END -->` markers; bake and strip rely on them.
2. Never inject twice.
3. Prefer in-place CSS edits over override blocks.
4. After bake, always remove the panel and run the verify grep (expect 0).
5. Warn before stripping that unbaked changes are lost.
6. The panel never writes source files; all source changes go through the agent or the user's Download.
7. Never publish a file that still holds the panel. A PreToolUse hook (`~/.claude/hooks/tweak-publish-guard.sh`) blocks an Artifact publish if `TWEAK:START` is still in the file.
