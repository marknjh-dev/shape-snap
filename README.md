# Shape Snap

A joyful, zero-dependency matching web app / PWA designed for toddlers on **iPad Safari**, featuring 5 illustrated learning packs (67 custom inline SVGs), gentle audio feedback, voice callouts, Untimed/Relaxed mode, and a math-gated Parent Settings panel.

- **Live iPad PWA:** https://marknjh-dev.github.io/shape-snap/
- **Current Version:** `v7.0.0`

---

## Install on iPad (Full-Screen Home Screen App)

1. Open **https://marknjh-dev.github.io/shape-snap/** in **Safari** on your iPad.
2. Tap the **Share** button (square with upward arrow).
3. Tap **Add to Home Screen**, then **Add**.
4. Launch **Shape Snap** from your Home Screen for full-screen, offline-ready play with no browser bar or Back button.

> Opening a local `.html` file from the iPadOS Files app or Google Drive preview invokes Quick Look, which sandboxes JavaScript and audio. Always use the Safari / Home Screen URL above.

---

## Features (`v7.0.0`)

- **5 Theme Packs (67 Unique Inline SVGs):**
  - **Shapes (10):** Circle, Square, Triangle, Star, Hexagon, Diamond, Heart, Arrow, Plus, Rectangle (shuffled high-contrast colors on board, crisp white silhouette in Target Box).
  - **Trucks (10):** Excavator, Dump Truck, Bulldozer, Tower Crane, Cement Mixer, Steamroller, Forklift, Tow Truck, Loader, Wrecking Ball (with playful sound subtitles in the Catalogue).
  - **Animals (10):** Dog, Cat, Elephant, Lion, Frog, Duck, Bunny, Bear, Owl, Pig (with playful sound subtitles in the Catalogue).
  - **ABC (26):** Uppercase `A`–`Z` visuals (barred `I`, `±14°` tilt cap), lowercase `"a"`–`"z"` spoken callouts so iPadOS drops `"Capital "`.
  - **0–10 (11):** Bold rounded numerals with underline bars under `6` and `9`, spoken words (`Zero`–`Ten`), and `±14°` tilt cap.
- **3 Difficulty Levels:**
  - **Easy:** `5` items, `5s` timer, `1.24×` scale, no tilt, `∞` tries (gentle golden wiggle hint + voice repeat on timeout).
  - **Standard (default):** `7` items, `4s` timer, `1.0×` scale, tilt at `10+` pts, `5 ♥`.
  - **Tough:** `10` items, `3s` timer, `0.84×` scale, immediate tilt, `3 ♥`.
- **Interactive Catalogue Soundboard:** Browse all 5 packs anytime; tap any card to hear its clean spoken name and see it bounce.
- **Parent Math Gate & Parent Settings (`⚙️`):**
  - Randomized addition gate (`Parents Only`) so toddlers can't accidentally open settings.
  - **Timer Mode:** `Timed` *(default)* or `Relaxed (Untimed)` with optional gentle auto-wiggle hint (`Off` / `6s` / `8s` / `10s`).
  - **Round Length:** `10`, `20` *(default)*, `30`, or `Endless` (celebrates every 10 stars), with `Best` & `Wins` tracked separately per round length.
  - **Voice & Speech:** Speed selector (`Slow` / `Normal` / `Brisk`), local iPad voice picker (`Auto` + installed English voices), and **Test Voice**.
  - **Pack Visibility Filter:** Show/hide packs on the Start screen (always keeping at least 1 visible; all 5 stay browsable in the Catalogue).
  - **Reset All Stats:** Two-step confirmation to clear saved records.
- **iPad Safari Hardening & Offline PWA:**
  - `navigator.audioSession.type = 'playback'` + inline 20ms silent WAV unlocker for Silent Mode audio.
  - `manifest.webmanifest`, opaque Berry Purple PNG touch icons (`180×180`, `192×192`, `512×512`), and network-first Service Worker (`sw.js`) for instant online updates and seamless offline play.

---

## Versioning & Changelog

Shape Snap uses `v<iteration>.<minor>.<patch>` displayed right below the **Play!** button on the Start screen. See [session-log-v2.md](./session-log-v2.md) for the full design record across Iterations 1–7.
