# Shape Snap — Session Log & Design Record (v2)

- **Date:** 2026-12-30
- **Local Workspace:** `/home/antigravity/shape-snap`
- **Original Windows Path:** `C:\Users\markn\.gemini\antigravity\scratch\shape-snap`
- **Google Drive Folder:** `02 Shape Snap/` (`id: 1bcb_IgGjS6OwqK714MY56Kx_Qtvlr-pM`)
- **Deliverables:** `index.html` (158.2 KB, 4,168 lines), `manifest.webmanifest`, `sw.js`, `icons/`, `README.md`, `session-log-v2.md`
- **Current Version:** `v7.0.0`
- **Live iPad PWA:** `https://marknjh-dev.github.io/shape-snap/`
- **GitHub Repository:** `https://github.com/marknjh-dev/shape-snap`

---

## 1. Objective
Build a responsive, single-page point-and-click web game where players identify and click a target shape within a countdown timer, featuring a full-viewport toddler-friendly game board, a prominent Target Preview Box, and a minimal top HUD.

---

## 2. Requirements Alignment (`/grill-me`)

### Actions Taken
Conducted a sequential design interview to resolve open architectural and gameplay choices before implementation:
1. **Tech stack & packaging:** Selected a single self-contained `index.html` (HTML5, CSS3, vanilla ES6 JS, zero external dependencies).
2. **Shape coloring & matching rule:** Selected shuffled high-contrast colors on the board each turn paired with a crisp white silhouette in the Target Preview Box.
3. **Difficulty & pacing:** Combined progressive timer reduction (stepping down every 10 points from `3.0s` toward a `1.5s` floor) with shape rotation starting at 10+ points.
4. **Wrong click & turn transitions:** Decided that wrong clicks deduct 1 life, shake and disable that clicked shape, and keep the active turn and timer running until the target is clicked, time runs out, or lives reach zero.
5. **Game mode:** Selected Classic mode only (3 lives) to keep the HUD and replay loop focused.

### Reasoning Summary
Resolving these five areas upfront ensured the visual rules, difficulty curve, and state transitions were unambiguous before writing code. Shuffling board colors against a monochrome target silhouette preserves true shape recognition, while locking in the single-file format and Classic-only mode kept the architecture lightweight and focused.

---

## 3. Architecture & Implementation

### Actions Taken
1. Designed the state machine (`IDLE`, `PLAYING`, `GAME_OVER`) with a `performance.now()` + `requestAnimationFrame` countdown loop and a transition lock to prevent double-click race conditions.
2. Implemented a two-phase collision-free spawn algorithm in `index.html`:
   - Measures the live board, top HUD, and bottom-left Target Preview Box with safe margins.
   - Uses bounded rejection sampling for uniform spatial distribution outside the target exclusion rectangle and away from other shapes.
   - Falls back to a deterministic shuffled grid on tight viewports and recalculates safe bounds on window resize.
3. Built the complete single-file game in `index.html`, including inline SVG geometry for all 5 shapes (`circle`, `square`, `triangle`, `star`, `hexagon`), responsive CSS styling and animations, `localStorage` persistence for high score and mute state, and synthesized Web Audio API sound effects.
4. Attempted a local Node.js syntax check via command line (`node` was not installed on PATH in the environment) and reviewed the implementation for state-transition and layout invariants.

### Reasoning Summary
Separating positioning, feedback animations, and shape rotation across nested DOM layers avoids CSS transform conflicts during gameplay. Measuring live DOM rectangles directly for the exclusion zone guarantees accurate safe margins across desktop and mobile viewports without hardcoded breakpoint assumptions.

---

## 4. Iteration 2 — Difficulty Levels & iPad / Toddler Edition (`/grill-me`)

### Actions Taken
1. Conducted a follow-up design interview tailored for a 3-year-old playing on an iPad:
   - Added 3 selectable difficulty levels on the Start screen with constant timers (removed progressive speed-up) and a **20-point win goal**:
     - **Easy:** `5.0s`, larger shapes, no rotation, unlimited tries (`∞`).
     - **Standard (default):** `4.0s`, standard touch-friendly shapes, rotation starting at 10+ points, 5 lives.
     - **Tough:** `3.0s`, slightly smaller shapes, immediate rotation from turn 1, 3 lives.
   - Added a celebratory 20-point **You Win!** screen with animated confetti, star rating, and fanfare, alongside a gentle **Nice Try!** screen and **Change Level** button.
   - Added optional friendly voice callouts (`speechSynthesis`) speaking each target shape name (with a HUD toggle and tap-to-repeat on the purple Target Preview Box).
   - Added iPad touch ergonomics (`pointerdown` instant tap response, generous invisible tap cushions, `touch-action: none` / `overscroll-behavior: none`, `viewport-fit=cover` safe-area insets, and `orientationchange` relayout).
   - Added per-difficulty Best (`X/20`) and Wins tracking in `localStorage`.
2. Updated `index.html` with all new difficulty, voice, confetti, victory, and iPad touch features.

### Reasoning Summary
Using `pointerdown` and generous tap cushions ensures toddler taps register reliably on iPad screens even with slight finger movement. Giving Easy mode unlimited tries and voice callouts builds confidence and shape vocabulary while preserving progressive challenge across Standard and Tough toward the 20-point celebration.

---

## 5. Iteration 3 — Center Target Box, End Game Button, Theme Packs & 5/7/10 Counts (`/grill-me`)

### Actions Taken
1. Resolved design details via Q&A:
   - Moved the purple **Target Preview Box** from bottom-left to **dead center** of the playable arena for easier visual tracking by a 3-year-old, with collision-free spawning all around it.
   - Added a big top-right **End Game** button during active play that pauses the timer, prompts a **Keep Playing / End Round** confirmation dialog, and returns to the Start screen when confirmed (or resumes with exact remaining time if canceled).
   - Added a **3-Pack Theme Selector** on the Start screen with 10 unique inline SVGs per pack:
     - **Shapes (Polygons):** Circle, Square, Triangle, Star, Hexagon, Diamond, Heart, Arrow, Plus, Rectangle (10 shuffled high-contrast colors on board + white silhouette in Target box).
     - **Trucks (Construction Vehicles):** Excavator, Dump Truck, Bulldozer, Crane, Cement Mixer, Steamroller, Forklift, Tow Truck, Loader, Wrecking Ball (friendly multi-color SVGs inside crisp circular badges).
     - **Animals:** Dog, Cat, Elephant, Lion, Frog, Duck, Bunny, Bear, Owl, Pig (friendly multi-color SVGs inside crisp circular badges).
   - Updated item counts per difficulty to **5 (Easy)**, **7 (Standard)**, and **10 (Tough)**, randomly sampled from the selected 10-item pack each turn, with Best/Wins tracked per pack and difficulty.
2. Updated `index.html` with the centered exclusion layout, 30 inline SVG illustrations, pause/confirm End Game flow, and 5/7/10 spawn tuning.

### Reasoning Summary
Centering the Target Preview Box shortens eye-travel distance on an iPad and opens a full 360-degree perimeter so up to 10 items fit cleanly without overlap. Pairing a prominent top-right End Game button with a pause-and-confirm modal makes quitting effortless for parents while guarding against accidental toddler taps.

---

## 6. Iteration 4 — Alphabets (A–Z), Numbers (0–10) & Toddler-Friendly Color Palette (`/grill-me`)

### Actions Taken
1. Resolved design details via Q&A:
   - Applied the attached Toddler-Friendly Color Palette (`#FFD23F`, `#FF6B8B`, `#4EA8DE`, `#52B788`, `#FF8A5B`, `#9B5DE5`) across the entire UI, switching the main board to a warm soft off-white (`#FFFDF7` / `#FFF7EB`) with zero harsh blacks (`#2F2A3B` / `#3A3248` soft charcoal ink) and a Berry Purple (`#9B5DE5`) dead-center Target box.
   - Added **Option 4 — ABC (Alphabets A–Z)** using uppercase letters with voice callouts and balanced 6-color shuffling.
   - Added **Option 5 — 0–10 (Numbers 0 to 10)** using bold rounded numerals, spoken number words (`Zero`–`Ten`), and an underline bar beneath `6` and `9` for clarity.
   - Capped letter and number tilt to `±14°` on Standard 10+ and Tough so confusable glyphs (`6`/`9`, `M`/`W`, `N`/`Z`) always remain unambiguous.
2. Updated `index.html` with the new 5-pack selector, warm off-white palette styling, soft-charcoal SVG illustrations, and letter/number SVG glyph renderer.

### Reasoning Summary
Using a warm off-white arena with soft charcoal outlines delivers high visual contrast without harshness while letting all six bright toddler palette colors stand out clearly. Uppercase letters, underline bars on 6 and 9, and gentle tilt caps prevent orientation confusion for a 3-year-old learning early literacy and numeracy.

---

## 7. Iteration 5 — Interactive Shape Catalogue (`/grill-me`)

### Actions Taken
1. Resolved catalogue UX details via Q&A:
   - Added a **Catalogue** button on the Start screen opening a dedicated, warm off-white catalogue modal.
   - Organized all 67 items into **5 category tabs** (**Shapes 10**, **Trucks 10**, **Animals 10**, **ABC 26**, **0–10 11**), showing one group at a time and pre-selecting the user's currently chosen pack.
   - Made every card interactive: tapping plays a chime, bounces the card, and speaks only the item's clean name (consistent with gameplay), while keeping the playful sound subtitle text (`Woof, woof!`, `Beep, beep!`, etc.) visible on Animal and Truck cards.
   - Added a prominent top-right **Close** button to stop speech and return cleanly to the Start screen.
2. Updated `index.html` with the catalogue UI, category tab navigation, and interactive sound playback.

### Reasoning Summary
Showing one category tab at a time keeps each pack compact and easy for a 3-year-old to browse on an iPad without disorienting scrolling, while combining spoken names with playful animal and truck sound phrases turns the catalogue into an engaging pre-game learning soundboard.

---

## 8. Iteration 6 — Full Rebuild, Easy-Mode Gentle Wiggle, iPad Hardening & Verification

### Actions Taken
1. Audited the original `session-log.md` and aligned on a two-step roadmap: rebuild and verify `index.html` first (**Option 1**), then plan next-iteration features (**Option 3**) once core functionality is locked down.
2. Resolved open design details before implementation:
   - **Easy Mode (`5.0s`, `∞` tries) timeout behavior:** Instead of resetting the round or playing a harsh error sound, triggers a **gentle golden wiggle/glow hint** (`.is-hint`) + soft chime + voice repeat on the matching target and smoothly refreshes the `5.0s` timer.
   - **Google Drive sync policy:** Always upload verified deliverables to the `02 Shape Snap/` Google Drive folder.
3. Rebuilt the complete single-file `index.html` (`3,118` lines, `117,610` bytes, zero external dependencies):
   - Full 5-pack / 67-item inline SVG library: `polygons` (10), `vehicles` (10), `animals` (10), `alphabets` (`A`–`Z`, 26, with barred `I`), and `numbers` (`0`–`10`, 11, with underline bars beneath `6` and `9` and spoken words `Zero`–`Ten`).
   - Dead-center Berry Purple (`#9B5DE5`) Target Preview Box with live SVG countdown progress ring, tap-to-repeat voice callout, and spoken number word pill (`Zero`–`Ten`) for `0–10`.
   - Two-phase 360° collision-free spawn engine (bounded rejection sampling + deterministic shuffled safe-grid fallback + responsive `resize`/`orientationchange` relayout).
   - iPad Safari ergonomics: 3 nested DOM layers (`.item-pos` → `.item-anim` → `.item-rot`), `+18px` invisible tap cushions (`9px` padding per side), primary-pointer multi-touch filtering (`e.isPrimary === false`), `gesturestart` pinch/zoom lock, `viewport-fit=cover` safe-area insets, `apple-mobile-web-app-capable`, Web Audio unlock on first gesture, and iOS-safe `speechSynthesis` (`45ms` micro-delay after `cancel()` + strong utterance reference `window.__shapeSnapUtterance` to avoid queue stalls).
   - Top-right **End Game** pause/confirm modal (**Take a Break?** → **Keep Playing** / **End Round**) preserving exact remaining milliseconds; 20-point **You Win!** celebration with 3 animated stars, foreground confetti canvas, and fanfare; Interactive 5-tab Catalogue modal.
4. Ran automated checks and live visual browser verification:
   - **JS Syntax Check:** `node --check` passed with zero errors.
   - **Asset Integrity Check:** Confirmed 5 packs, 67 unique IDs & valid SVGs, underline bars exclusively on `6` and `9`, and `maxTiltDeg <= 14` for `alphabets` and `numbers`.
   - **Spawn Layout Stress Test (1,800 Runs):** Tested 200 iterations × 3 difficulties (`Easy` 5, `Standard` 7, `Tough` 10) × 3 iPad viewports (`1024×768` Landscape, `768×1024` Portrait, `820×1180` iPad Air): **0 item overlaps, 0 target box collisions, 0 out-of-bounds placements, and 0 Phase 2 fallbacks**.
   - **Live Browser Verification (`1024×768` & `768×1024`):** Verified zero uncaught JS errors across Start screen, all 5 Catalogue tabs (including tap bounce and subtitles), Tough Shapes, wrong-tap life deduction & disable, End Game timer freeze/resume, natural 5s Easy-mode gentle wiggle hint, full 20/20 **You Win!** run, `localStorage` persistence across reload, Portrait Trucks Standard, and Portrait 0–10 Tough (confirmed all tilt angles satisfy `|deg| <= 14`).
5. Applied four visual/polish fixes discovered during screenshot inspection:
   - Added an inline SVG star favicon (eliminates the `/favicon.ico` 404 console warning).
   - Raised `#confetti-canvas` to `z-index: 55` so celebration confetti renders sharply in front of the dimmed modal backdrop.
   - Displayed spoken number words (`Zero`–`Ten`) inside the center Target Box pill for `0–10`.
   - Set `node.disabled = true` alongside `.is-wrong` on wrong-tapped items (both on tap and on re-render).
6. Uploaded verified `index.html` to `02 Shape Snap/` on Google Drive (`id: 1SKvtv0_9FCYbUaX9mCZxse4ZOFjeyTkG`).

### Reasoning Summary
A gentle wiggle hint on Easy mode timeout removes timer anxiety for 3-year-olds while preserving soft visual pacing cues and voice reinforcement. Hardening multi-touch input, Web Audio unlock, and `speechSynthesis` sequencing directly addresses common iOS Safari pitfalls before real-device testing. Combining a 1,800-layout automated stress test with screenshot review across both iPad orientations locks down core quality so Iteration 7 (**Option 3**) can focus purely on new features.

---

## 9. Iteration 6.1 — Real-Device iPad Playtesting Fixes (Tower Crane, Safari Audio & Alphabet TTS)

### Actions Taken
1. **Tower Crane SVG Redesign (`vehicles` pack):**
   - Replaced the mobile truck-style `crane` illustration with a tall yellow **tower crane** (vertical lattice mast, A-frame peak with guy-wire cables, horizontal truss jib, gray left counterweight block, white/sky-blue operator cab, dark-gray base pedestal, and suspended orange beam load) so it is unmistakable next to **Tow Truck** and **Wrecking Ball**.
   - Verified via `node --check` and live `1024×768` browser inspection in **Catalogue → Trucks** and **Trucks · Tough** gameplay with zero clipping against the circular badge rim.
2. **iPadOS Safari Audio & Speech Hardening:**
   - Resolved silence on iPad Safari caused by Silent Mode (`ambient` audio session), untrusted `pointerdown` unlock gestures, unhandled `'interrupted'` `AudioContext` states, oscillators scheduled before `ctx.resume()` resolved, and `setTimeout`-wrapped `speechSynthesis` breaking user-gesture activation.
   - Added `navigator.audioSession.type = 'playback'` (iPadOS 17+) plus a verified 20ms inline PCM silent WAV (`<audio playsinline>`) unlocker, 1-sample silent Web Audio buffer unlock, `masterGain` (`0.85`) with boosted iPad speaker gains, deferred tone scheduling after `resume()`, foreground re-arming (`visibilitychange` / `pageshow`), local English voice selection (`localService !== false`), idle synchronous `speechSynthesis` without unnecessary `cancel()`, document-level capture unlockers (`touchend`, `mouseup`, `click`, `keydown`), `click` listeners on UI controls/Catalogue/Target Box, and synchronous Turn 1 start inside the **Play!** click handler.
   - Verified via automated Node unit tests (covering WAV header integrity, both `'suspended'` and `'interrupted'` states, `audioSession: 'playback'`, and idle vs. busy speech paths) and a full live browser regression pass with zero console/page errors.
3. **Alphabet Spoken Pronunciation (`/grill-me`):**
   - Changed `ALPHABET_ITEMS` `spoken` strings from uppercase `"A"`–`"Z"` to lowercase `"a"`–`"z"` so iPadOS Safari drops the `"Capital "` prefix and speaks each letter cleanly using the iPad's native voice (while keeping all on-screen glyphs uppercase **`A`–`Z`** across gameplay, Target Preview Box, and Catalogue).
4. **Start Screen Version Indicator (`v6.1.0`):**
   - Added `APP_VERSION = 'v6.1.0'` and a subtle right-aligned `#app-version` label beneath `.start-footer` (`Play!`) to track which build is currently published, verified at `1024×768` with zero overflow or console errors.
5. Synced updated `index.html` and `session-log-v2.md` in place on Google Drive (`02 Shape Snap/`).

### Reasoning Summary
Real-device testing on iPad Safari surfaced three practical UX issues—truck silhouette confusion, WebKit audio/speech gating, and Apple TTS announcing `"Capital A"` for single uppercase characters. Keeping the visual alphabet uppercase while passing lowercase `"a"`–`"z"` to `speechSynthesis` eliminates `"Capital "` across gameplay, hints, target repeat, and Catalogue without hardcoding regional phonetic overrides (e.g., letting the iPad's voice handle `"z"` naturally). Displaying a quiet build version right beneath the Start footer lets parents verify immediately whether the iPad is running the latest published copy.

---

## 10. Iteration 7 (`v7.0.0`) — iPad PWA, Parent Math Gate, Untimed Mode & Settings

### Actions Taken
1. **Aligned on Phase A + B scope (`/grill-me`)** while parking Phase C (new learning packs / phonics) for `v8.0.0`, and switched GitHub publishing target to the **`marknjh-dev`** organization (`marknjh-dev/shape-snap` → `https://marknjh-dev.github.io/shape-snap/`).
2. **Phase A — iPad PWA & Offline Support:**
   - Generated opaque, 4× supersampled full-bleed Berry Purple (`#9B5DE5`) + Sunshine Yellow (`#FFD23F`) star PNG icons via Pillow: `icons/icon-180.png`, `icons/icon-192.png`, and `icons/icon-512.png`.
   - Added `manifest.webmanifest` (`display: "standalone"`, `background_color: "#FFFDF7"`, `theme_color: "#9B5DE5"`) and `sw.js` (network-first with offline cache fallback keyed to `shape-snap-v7.0.0`).
   - Added `<link rel="manifest">`, `<link rel="apple-touch-icon" sizes="180x180">`, and safe `http:`/`https:` Service Worker registration in `index.html`, plus `README.md` with iPad Safari **Add to Home Screen** steps.
3. **Phase B — Parent Math Gate & Parent Settings (`shapeSnap_settings_v1`):**
   - Added a subtle `⚙️` button on the Start screen opening a randomized addition **Parents Only** math gate (`What is A + B?` with 3 large tactile answer choices; wrong answers shake the card, show `"Oops, try this one!"`, and regenerate a fresh equation).
   - Added **Timer Mode** (`Timed` default vs. **`Relaxed (Untimed)`**), preserving each level's hearts (`Easy ∞`, `Standard 5 ♥`, `Tough 3 ♥`), showing a calm full ring on `#target-box.is-relaxed`, and offering an optional **Gentle Auto-Wiggle Hint** (`Off` · `6s` · **`8s` default** · `10s`).
   - Added **Round Length** (`10` · **`20` default** · `30` · `Endless` with celebratory toast every 10 stars) tracking `Best` and `Wins` separately per round length while keeping Classic `20`-star `v3` keys backwards-compatible.
   - Added **Voice & Speech** controls (speed: `Slow 0.78×` · `Normal 0.92×` · `Brisk 1.05×`, local English voice picker, and **Test Voice**).
   - Added **Pack Visibility Filter** (Start screen hides unchecked packs while enforcing `>= 1` visible pack and using Safari-safe responsive grid rules; all 5 packs remain browsable in the **Catalogue**).
   - Added **Reset All Stats** with two-step inline confirmation.
   - Bumped `APP_VERSION` to **`v7.0.0`**.
4. **Verification & Polish:**
   - Passed `node --check` on both `index.html` inline JS and `sw.js`, verified `manifest.webmanifest` and opaque RGB PNG dimensions (`180×180`, `192×192`, `512×512`).
   - Passed automated Node VM unit tests (`APP_VERSION === 'v7.0.0'`, empty `visiblePacks` fallback, per-goal `recordKey`, `Speech.setRate`/`setVoiceURI`, Relaxed Tough timeout keeping all 3 hearts, and 1,800-run spawn stress test with zero overlaps).
   - Passed live browser verification at `1024×768` and `768×1024` with zero console/page errors across Start screen, math gate, Parent Settings, hidden-pack Start vs. full 5-tab Catalogue, Relaxed/Untimed gameplay with calm ring & golden hint glow, 2-step Reset Stats, and reload persistence. Fixed a minor bug caught during testing where `renderParentGateProblem()` overwrote `"Oops, try this one!"` on wrong answers.
5. Synced `index.html` and `session-log-v2.md` in place on Google Drive (`02 Shape Snap/`) and published to `marknjh-dev/shape-snap` (GitHub Pages).

### Reasoning Summary
Keeping adult controls behind a math gate preserves the clean 2-step toddler Start screen while giving parents flexible pacing (Untimed mode), round lengths, voice tuning, and pack focus. Pairing a network-first Service Worker with real PNG Apple Touch Icons enables full-screen **Add to Home Screen** play on iPad with automatic online updates and offline reliability.

---

## 11. Reusable Reference Notes
- **Live iPad PWA:** `https://marknjh-dev.github.io/shape-snap/` (open in Safari → **Share → Add to Home Screen** for full-screen standalone play; avoid iPadOS Files/Drive Quick Look).
- **GitHub Repository:** `https://github.com/marknjh-dev/shape-snap` (`main` branch, GitHub Pages enabled).
- **Versioning:** `v<iteration>.<minor>.<patch>` (`APP_VERSION` constant + `#app-version` on Start screen + `CACHE_NAME` in `sw.js`, currently `v7.0.0`); bump on each publish.
- **Local path:** `/home/antigravity/shape-snap/`
- **Google Drive folder (`02 Shape Snap/`):** `1bcb_IgGjS6OwqK714MY56Kx_Qtvlr-pM`
  - `index.html`: `1SKvtv0_9FCYbUaX9mCZxse4ZOFjeyTkG`
  - `session-log-v2.md`: `1B1sDTYK0XR39fikq1xFtL6hySmafnYjM`
  - `session-log.md` (original Iterations 1–5): `1F8uHcGeUczvClV1fRIEaim9LNNAJbR5Y`
- **Color palette:**
  - **UI & canvas:** Warm off-white (`#FFFDF7` / `#FFF7EB`), soft charcoal ink (`#2F2A3B`, `#5A516B`, `#847B94`).
  - **Core 6 playful colors:** Sunshine Yellow (`#FFD23F`), Bubblegum Pink (`#FF6B8B`), Sky Blue (`#4EA8DE`), Meadow Green (`#52B788`), Juicy Orange (`#FF8A5B`), Berry Purple (`#9B5DE5`).
  - **Extra 4 colors (10-item Tough Shapes):** Strawberry Red (`#FF5964`), Bright Teal (`#2EC4B6`), Periwinkle Blue (`#6C7AF2`), Apple Lime (`#95D13B`).
- **Difficulty presets (Default goal `20` stars; configurable `10`/`20`/`30`/`Endless`):**

  | Level | Timer (Timed Mode) | Items | Scale | Tilt | Lives | Timeout Behavior (Timed) |
  | :--- | :---: | :---: | :---: | :--- | :---: | :--- |
  | **Easy** | `5.0s` | `5` | `1.24x` | None (`0°`) | `∞` | Gentle golden wiggle hint + voice repeat + timer refresh |
  | **Standard** *(default)* | `4.0s` | `7` | `1.0x` | At `10+` pts | `5` | `-1` life + brief target reveal + next turn |
  | **Tough** | `3.0s` | `10` | `0.84x` | Turn `1` | `3` | `-1` life + brief target reveal + next turn |

  *(In **Relaxed / Untimed** mode, countdown timer and timeout penalties are disabled on all levels; optional gentle auto-wiggle hint defaults to `8s`.)*

- **Theme packs & Catalogue (67 items total):**
  - `polygons` (10 shapes, `maxTiltDeg: 34`, white silhouette in Target Box)
  - `vehicles` (10 trucks including tall yellow tower crane, `maxTiltDeg: 14`, badge SVGs + sound subtitles in Catalogue)
  - `animals` (10 animals, `maxTiltDeg: 14`, badge SVGs + sound subtitles in Catalogue)
  - `alphabets` (`A`–`Z`, 26 uppercase visual letters with barred `I`, lowercase `"a"`–`"z"` spoken strings, `maxTiltDeg: 14`)
  - `numbers` (`0`–`10`, 11 numerals with underline bars beneath `6` and `9`, spoken words `Zero`–`Ten`, `maxTiltDeg: 14`)
- **Persistence keys (`localStorage`):** `shapeSnap_records_v3`, `shapeSnap_theme_v3`, `shapeSnap_diff_v2`, `shapeSnap_muted_v1`, `shapeSnap_voiceMuted_v2`, `shapeSnap_settings_v1`.

---

## 12. Upcoming Roadmap (Phase C — Parked for `v8.0.0`)
Candidate learning packs & features to plan next:
- **Adaptive pack grid** (`4×2` or scrollable snap row) to hold 8+ packs cleanly on iPad Portrait & Landscape.
- **Colors pack** (10 colors using identical neutral paint-splash/crayon badges so shape never gives away color).
- **Lowercase `abc` pack** (single-story `a`/`g` SVG glyphs, `0°` or `±8°` tilt cap, baseline indicators for `b`/`d`/`p`/`q`/`n`/`u`, plus optional Big→Little match mode).
- **Phonics / Letter Sounds pack** (decide between TTS anchor phrases like `"A, Apple"` vs. 26 tiny bundled phonetic audio clips).
- **Shapes + Colors combo pack** and **Foods / Fruits pack**.
