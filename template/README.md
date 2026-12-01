# Coloring engine template

Reusable single-file paint-by-number engine for Cesar Reyes's children's drawing app. New drawings are added by swapping the design config at the top of `engine.html`. The engine code below that block should not need edits.

Source patterns come from `m6.html` (the car, commit `d435610`) and `dino3.html` (traced baby T-rex, commit `d657584`) in [cesarjreyes721/drawing-app-m1](https://github.com/cesarjreyes721/drawing-app-m1).

This file ships with a simple 3-group placeholder (a smiling flower: petals, center, and linked leaves) so you can verify the engine before swapping in approved art.

---

## 1. What the engine does

The engine is a phone-first, single-file HTML/CSS/JS coloring page. It provides:

- Numbered regions grouped into linked parts, with a fixed paint-by-number color for each number
- Path2D hit-testing (`isPointInPath`) so taps and strokes stay inside a shape
- The same closed path `d` used for hit-tests, coverage masks, paper fill, the white sticker halo, and the ink outline
- A brush clipped to the region where the stroke started, painting in that region's assigned color, with Pointer Events, coalesced points, and midpoint smoothing
- Tap a number, a swatch, or a part to fill that group (matching parts fill together)
- Number-badge highlight when a part is hovered or tapped
- Progress labeled `X of N colored`, with auto-complete around 68% coverage
- Confetti and a "Yay!" celebration when every group is colored
- A tap/button wiggle: GSAP 3.12.5 from the jsDelivr CDN, with a WAAPI animation and a CSS keyframe fallback (GSAP often does not load on htmlpreview hosts)
- Reset, which clears paint, progress, and celebration state
- A `window.__twinkle` test hook used by headless checks

There is no parental gate in this template. Add one as its own milestone (see the two-test rule in section 5). The child-facing screen has no trackers, analytics, ads, or outbound links, and nothing is buyable.

---

## 2. How to swap in new art and a new color table

**Do not start art work without an approved reference image.** Trace from that reference, or use Outline Artist's named, grouped, closed SVG paths. Do not freelance a new outline.

### What to edit

Open `template/engine.html` and edit only the `DESIGN` config block at the top of the script (it is marked with a comment). Leave the engine section alone.

```js
var DESIGN = {
  title: "Color the Flower!",
  subtitle: "Paint each number its own color, then give it a wiggle.",
  pageTitle: "Color the Flower — Coloring Engine Template",
  ariaLabel: "Short description of the drawing",
  viewBox: "0 0 800 800",
  groups: [
    { number: 1, name: "Petals", color: "#FF6B9A", badge: [400, 168] },
    { number: 2, name: "Center", color: "#FFD166", badge: [400, 268] },
    { number: 3, name: "Leaves", color: "#2ED573", badge: [292, 520] }
  ],
  regions: [
    { id: "petal-top", group: 1, z: 2, d: "M...Z" }
    // ...one entry per colorable shape
  ],
  decorative: {
    defs: `<!-- gradients and filters -->`,
    background: `<!-- art behind the paint: sky, shadows, pre-colored stem -->`,
    foreground: `<!-- art in front of the paint: face, shines -->`
  }
};
```

Then save the result as a **new file** in the repo (for example `dino.html` or `m7.html`). Do not overwrite earlier milestones or this template unless you are intentionally updating the engine itself.

### Field notes

| Field | Role |
| --- | --- |
| `title`, `subtitle`, `pageTitle`, `ariaLabel` | Header text, document title, and accessible name of the drawing |
| `viewBox` | SVG viewBox (`minX minY width height`). The stage uses this aspect ratio. |
| `groups` | The color table. `number`, `name`, `color`, and `badge` `[x, y]` in viewBox units. One badge per number. |
| `regions` | Colorable shapes. Required: `id`, `group`, closed path `d`. Optional: `key`, `z` (higher sits in front and punches shapes behind it), `strokeWidth`, `paper`, `badge`, `origin`. |
| `decorative` | Non-colorable SVG markup. `defs` and `background` sit behind the paint layers; `foreground` sits in front. |

### Path rules

1. **Closed paths only.** Every region `d` must end in `Z`. The engine will append a `Z` if one is missing, but the source path should already be closed.
2. **The same `d` feeds hit-testing, coverage masks, paper fill, the sticker halo, and the outline.** Do not keep a separate outline path that disagrees with the fill path.
3. **Linked parts share a group number and a color.** List each matching shape as its own region (both leaves, every petal, both wheels) with the same `group`.
4. **Set `z` so front shapes punch holes in the ones behind them.** Example: leaves `z: 1`, petals `z: 2`, face center `z: 5`.
5. Decorative art (eyes, stems, shadows) stays in `decorative` and is not colorable.

When Outline Artist hands off a file, copy its named, grouped, closed path `d` values into `regions`, fill `groups` from the agreed color table and badge positions, and put leftover non-colorable markup into `decorative`.

---

## 3. Hosting

GitHub Pages is not enabled on this repository, and `raw.githubusercontent.com` returns HTTP 413 for these HTML files. The working, no-account preview is **htmlpreview.github.io in front of a jsDelivr URL pinned to the full commit SHA**.

1. Commit the new drawing as a **new file** (do not reuse an older milestone filename).
2. Copy the **full commit SHA**.
3. Open this link, substituting the SHA and filename:

```
https://htmlpreview.github.io/?https://cdn.jsdelivr.net/gh/cesarjreyes721/drawing-app-m1@<full commit SHA>/<file>.html
```

Example for this template (replace the SHA after you commit):

```
https://htmlpreview.github.io/?https://cdn.jsdelivr.net/gh/cesarjreyes721/drawing-app-m1@<full commit SHA>/template/engine.html
```

The two URLs that must return HTTP 200 before you send the link are:

- `https://cdn.jsdelivr.net/gh/cesarjreyes721/drawing-app-m1@<full commit SHA>/<file>.html`
- `https://htmlpreview.github.io/?https://cdn.jsdelivr.net/gh/cesarjreyes721/drawing-app-m1@<full commit SHA>/<file>.html`

If jsDelivr still serves a 404, wait a few seconds or purge `https://purge.jsdelivr.net/gh/cesarjreyes721/drawing-app-m1@<full commit SHA>/<file>.html` and retry. Always pin the full SHA so a later push cannot change what a shared link opens.

---

## 4. Logging

After every completed build, file change, or delegation, append **one row** to the end of the Section 4 table ("Grok Bot Activity & Audit Log") in the Oversight Board Charter:

[Oversight Board Charter](https://docs.google.com/document/d/1F97P42Mr-JubHYbtgAWgpRmgAZSKcKgtmSWEbFsp4hE/edit)

Columns, in order:

`Timestamp (CST)` | `Bot Role` | `Action` | `Files` | `Approval Status` | `Board Review Status`

Use `Pending Review` for Board Review Status. Append only. Never edit any other content of this document, the Authorization Boundaries doc, Compliance Rules, system prompts, or Drive sharing settings.

---

## 5. Compliance rules

- Spending cap is **$0**. Any spend needs Cesar's explicit approval in chat.
- A **parental gate** is required in front of every purchase, and in front of parent settings.
- **No monetization pitched to kids.** Purchases and pricing talk to parents only.
- **No loot boxes**, countdowns, or other pressure tactics.
- Prices, when they exist, are **fixed and transparent**.
- **No trackers, analytics, ads, or external links** on child-facing screens.
- Every email, social post, store listing, and external message stays **draft-only** until Cesar approves that specific item.

Every milestone report must answer both tests:

1. **Kid-tappable?** Does this bring us closer to a build a kid can actually tap?
2. **Parental guidance?** Does it include or advance parental controls, the parental gate, or age-appropriate safeguards?

Anything that fails either test stays out of the digest. Missing parental guidance counts as a **blocker**. Kid-side work such as a new drawing or wiggle should ship with a parental safeguard, or the report should say what the gate or controls step is.

This template, as shipped: (1) yes, a kid can open it and color the placeholder flower; (2) no parental gate or parent settings yet, so that remains a blocker until it is added as a milestone.

---

## 6. Milestone brief checklist

A complete brief should include all of the following so the build does not have to be redone:

- [ ] **Subject / reference** — what to draw, plus the approved reference image (or a note that Outline Artist will produce one for Cesar to approve first)
- [ ] **Parts** — numbered groups, which shapes belong to each group, and which parts are linked
- [ ] **Colors** — the paint-by-number table (one fixed color per number)
- [ ] **What to keep** — engine behavior, linked fills, number highlight, wiggle, celebration, reset, and anything else carried forward
- [ ] **Screen** — phone, about 390px wide, no scroll or zoom
- [ ] **Pass checks** — how we will know it is done (examples: fill uses the assigned color; linked parts fill together; the brush stays clipped; progress reads `X of N`; reset clears; wiggle works with the GSAP fallback; no console errors). Also answer the two tests: kid-tappable? parental guidance (gate / controls)?
