# פלא (Pela) – project notes for Claude Code

Kids' (ages 5–9) Bible-story search-and-discover app. Hebrew, RTL. Target device: iPad Pro 12.9" portrait.
Owner: a Hebrew-speaking student. Talk to her in Hebrew, short and plain.

## Where things live
- **Design source of truth (Claude Design artifact):** https://claude.ai/artifact/Ya7WTq1qYqtE81PDzpJmqN (boards are `.dc.html` files, 834×1194). She edits it in parallel. Do NOT modify it unless she explicitly asks, and warn her before overwriting anything.
- **This repo:** `yaelgol21/pele-app` (static site, no build). Vercel project `pele-app`, auto-deploys on every push.
  - `main` = old version, live at https://pele-app.vercel.app. Merge to `main` ONLY after she approves.
  - `ipad-1024x1366` = current work (branch preview URL: `pele-app-git-ipad-1024x1366-yael20021-6707.vercel.app`).
- **Claude artifact prototype** (same screens inside Claude): https://claude.ai/artifact/WSerDG8bpXezqXrNEYXu3m. It is a copy, republished by hand. Keep it in sync when the repo changes (it has no manifest/icons).

## Structure
- `index.html` shell: iframes `Flow01Intro.dc.html`, scales the 834×1194 design to the screen width and lets height adapt (`h = vh/scale`) so the app fills the iPad with no margins. Landscape = letterboxed contain.
- 25 boards: `Flow01Intro`, then per story `Flow{Adam,Trees,Animals,Eve,Snake,Fig}` × `01Search`, `02Riddle`, `02bWrong`, `03Correct`. Flow: Intro → Adam → Trees → Animals → Eve → Snake → Fig. "ממשיכים" in FigCorrect has no destination yet.
- `assets/` (garden.png map 8000×2000, fonts Ploni 300–800 + Asimon, character PNGs), `support.js` (design-canvas runtime), `manifest.webmanifest` + `icons/` (Add to Home Screen, standalone).

## Hard rules from the owner
- Layout is the ORIGINAL design (834 wide), scaled up to the iPad. The iPad must look identical to the design. Don't change colors, typography, content or the design language. Don't stretch screens.
- Height is fluid: search-board UI is anchored with `bottom`, map window `top:186px;left:0;right:0;bottom:0`; header is 186px.
- Popups: all popups of one story share the same `top`, computed as `calc((100% + 186px - MAXpx)/2)` where MAX = tallest popup of that story (Adam 733, Trees 825, Animals 867, Eve 767, Snake 907, Fig 783). Update MAX if a popup's content changes.
- Sound button is always 64×64 (icon 32). White header strip stays visible. No green ring on found items (only the "מחפשים" tile turns green with a check).
- Copy: say "אלוהים" (not "ה'") in Pela's voice; quote the verse only after a correct answer; mistakes start with "כמעט!"; never leave a single word alone on a line (reword instead).

## Behaviors added on top of the design (repo + prototype only, not in the canvas)
- Map position persists between screens: `sessionStorage` key `pela-view` = `{s,tx,ty}`. Search boards read/write it; riddle/wrong/correct boards re-apply it with a MutationObserver script in `<head>`. Map must stay where the child stopped.
- Soft animations: `.pop`, `.scrim`, `.soft` keyframes; `font-display:block` on all fonts (no flash between screens).
- Search boards size the map to the window (`VW/VH` getters + resize listener).

## Testing
No build. Serve locally (`python3 -m http.server`) and use Playwright Chromium at 834×1112 (iPad-equivalent after scaling) and the shell at 1024×1366. Fonts from Google (Heebo) are blocked in some sandboxes – harmless.

## Open items
- Canvas (Design artifact) is still the old 834 design: no map persistence, still shows the green ring and mixed sound-button sizes. Offer to sync only if she asks.
- Fig leaf and tree-of-life hotspot positions are estimates.
- Real landscape layout is not designed.
- Merge `ipad-1024x1366` → `main` pending her approval.
