# Spectra: notes for Claude Code

Spectra is a private Android food diary, similar to Cronometer. It tracks 90+ nutrients, shows where every number comes from, and tells you what to change. There's no account, no server, no analytics and no ads. All data stays on the phone.

- Repository: https://github.com/m0n0t0ne0ne/spectra (public; anything committed here is public)
- Website: https://m0n0t0ne0ne.github.io/spectra/ (served from `docs/`)
- Android package: `io.github.m0n0t0ne0ne.spectra`; debug builds are `io.github.m0n0t0ne0ne.spectra.debug`
- minSdk 29 (Android 10), targetSdk 35
- Release signing certificate SHA-256: `D3:83:DB:A8:E0:45:83:83:64:D0:5A:D6:3C:88:00:B5:78:89:F3:67:3F:9F:F7:8B:C9:F4:B4:69:6E:4F:6E:E6`

See `HANDOFF.md` for where work left off and what's open.

## How the owner likes to work

- **Give step-by-step instructions.** Don't assume the owner knows the next step, especially for GitHub, installing and phone settings.
- **Show a mockup or screenshot first** for any visual change the owner hasn't seen. They often refine or cancel after seeing it. Don't release a visual change before they've seen it.
- **Explain the numbers.** The owner checks the math. When two numbers disagree, explain why, then fix the cause. Show the formula with their actual values.
- **Use exact published values** (brand labels, USDA, the Compendium of Physical Activities) over estimates, and cite the source.
- **No backups feature.** The owner uses Export for anything they want to keep.
- **Food card edits:** preview first with a Save button. Back discards silently, with no undo toast.
- **No Gemini, Claude or other AI API inside the app.** The owner uses the Ask Gemini button (opens the Gemini app) and pastes the answer back. Never add an API key field or network call to an AI service.
- Keep product names exactly as the database gives them (for example "Shingle" in a cheese name is real packaging terminology).
- The app matters more than the website. Website work is low priority.
- Ask before releasing. The owner says "push and release" when they want a release. Once they say so, do the whole thing without more approvals: push, watch the release, and install it on the connected phone.
- Change only what the owner asks for. Don't add or re-offer your own improvement ideas.

## Architecture

- **Web app** in `web/`: dependency-free vanilla ES modules with hash routing (`#/day/2026-11-12`, `#/insights`, `#/foods`, `#/report/<date>`, `#/settings`, `#/scan?date=…&meal=…`, `#/food/<id>?date=…&meal=…`). `render()` rebuilds `#main`; clicks go through one delegated handler that switches on `data-act`. No build step, no npm packages.
- **Android shell** in `android/`: a Kotlin WebView (`MainActivity.kt`) that serves `web/` from the APK at `https://appassets.androidplatform.net` (WebViewAssetLoader). Gradle's `copyWebApp` task copies `web/` into `assets/www/` at build time. `ScannerActivity.kt` is the barcode scanner (CameraX + ML Kit).
- **Native bridge** (`window.AndroidBridge`): `storeRead` / `storeWrite` / `storeInfo` (file storage via AtomicFile), `scanBarcode`, `saveFile` / `pickFile` (export and import), `readClipboard`, `shareToGemini`, `appVersion`, `fetchText` (only for `api.upcitemdb.com`).
- **Storage keys:** `nt.settings`, `nt.foods`, `nt.log`, `nt.weights`, `nt.activities`. The app is excluded from Android backup. Exports never include API keys. In a plain browser the same keys live in localStorage.
- **Content Security Policy** (in `web/index.html`) allows network calls only to Open Food Facts, USDA and UPCitemdb.
- **Permissions:** Internet, Camera (scanner only, marked not required) and Vibrate (long-press reorder). Nothing else; keep it that way.

### Main files

| File | What it does |
|---|---|
| `web/js/app.js` | All screens and event handling (about 3,000 lines) |
| `web/js/store.js` | Data, targets, BMR (Mifflin-St Jeor), activity levels and `ACTIVITY_TYPES`, burned, export/import |
| `web/js/insights.js` | Insights analysis and charts; limit detail sheet |
| `web/js/nutrients.js` | Nutrient catalog, units, `fmt()` |
| `web/js/nutrient-info.js` | Dietary Reference Intakes, upper limits, nutrient descriptions |
| `web/js/pipeline.js` | Barcode lookup: Open Food Facts → USDA → UPCitemdb (no AI) |
| `web/js/api.js` | Open Food Facts and USDA calls |
| `web/js/lookup.js` | `fetchText` bridge and UPCitemdb |
| `web/js/paste.js` | Reads pasted Gemini answers on the device |
| `web/js/prompts.js` | The Ask Gemini prompt |
| `web/js/foodicon.js` | Food kinds and icons |
| `web/js/scanner.js` | Browser barcode scanner fallback (the APK uses the native scanner) |
| `web/sw.js` | Service worker; cache name `spectra-X.Y.Z`; `SHELL` lists every JS module |
| `tools/demo-data.js` | Demo data ("Alex") for screenshots and tests |
| `tools/screenshots.py`, `tools/howto_videos.py` | Website screenshots and how-to clips (Playwright) |

## Rules learned the hard way

- **Performance:** `read()` in store.js parses the whole JSON on every call. Never call `store.log()`, `store.day()`, `store.foods()` or `totals()` without its `foods` argument inside a per-day or per-entry loop. Read once, then pass the data in (`totals(entries, foods)`). `store.food(id)` is cached and returns a copy, so it's safe in loops. Before 1.0.11, Insights took about 12 s on a phone because of this.
- **Reuse `Intl.DateTimeFormat` instances**; don't call `toLocaleDateString(…, options)` in loops.
- **One source of truth for targets:** use `energyTargetFor(date)`, `dayEnergy(date)` and `workoutKcal(date)` from store.js. Don't re-derive them in a screen.
- When you add a JS module, add it to `SHELL` in `web/sw.js`.
- Commits made here have been authored as `m0n0t0ne0ne <m0n0t0ne0ne@users.noreply.github.com>`.

## How the numbers work

- **Burned** = BMR + daily activity + logged workouts (+ digestion if TEF is on). Counted in whole calories.
- **BMR** uses the weigh-in on that day, or the latest one before it. Burned › shows which weigh-in.
- **Daily activity:** four presets (Sedentary ×1.2, Light ×1.375, Moderate ×1.55, Very ×1.725) or Custom, entered as kcal a day or as a × BMR multiplier.
- **Energy target from the weight goal** = maintenance ± 500 kcal per lb/week. Each day uses its own weight, so past days stay stable. Logged workouts can add to that day's target.
- **At Maintain with the target set from the goal**, target = burned, so the third Energy tile shows protein instead of repeating the surplus.
- **Workout calories** = MET × weight in kg (lb × 0.45359237) × hours, rounded. Weightlifting is 3.5 MET (Compendium 02054, which matches the owner's routine: 8–10 reps, 90 s between sets, 3 min between exercises). Strength training is 5.0. A number typed into Calories is kept and never recalculated, but tapping an activity chip resets it to the formula.
- **Energy bar:** the whole bar is what you ate, split by macro. The vertical line is the target; anything right of it is over. A redesign with a separate "over" color was mocked up and declined.
- **Limits:** sodium 2,300 mg (CDRR; adequate intake 1,500 mg); saturated fat under 10% of calories; added sugar under 10% of calories, capped at 50 g; omega-6 : omega-3 ratio 4 : 1 or lower.
- **Not scored:** fluoride (comes from water) and omega-6 (judged by its ratio). Nutrients most of a day's foods don't list (such as chromium and iodine) are left out of the score, with a note saying so.

## Checking changes

There's no unit test suite. What has worked:

1. `for f in web/js/*.js web/sw.js; do node --check "$f"; done` (CI runs this too).
2. Serve `web/` with any static server, load it in Playwright at 390×844, mock `window.AndroidBridge` with localStorage, and load `tools/demo-data.js` (see `tools/screenshots.py` for the pattern).
3. For refactors and speed fixes, render the same screens from the old commit (`git worktree add /tmp/old HEAD`) and the new code, then diff `#main`'s text. They should be identical.
4. For speed, use Chrome's CPU throttling (`Emulation.setCPUThrottlingRate` 5 ≈ a mid-range phone) and a large dataset (200 foods, 120 days × 14 entries).
5. Then check on the real phone (below).

## Testing on the owner's phone

The phone connects by USB with USB debugging on.

- `adb devices` should list it. If it says "unauthorized", ask the owner to unlock the phone and tap **Allow**.
- Build and install a debug build: `cd android && ./gradlew installDebug`. It installs as a separate app (`…spectra.debug`) next to the real one, with its own empty data. To test with real data, have the owner Export from the real app and Import into the debug app. Don't uninstall or overwrite the real app.
- Inspect and profile the WebView: open `chrome://inspect/#devices` in desktop Chrome. Debug builds should show up automatically. If they don't, add `if (applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE != 0) WebView.setWebContentsDebuggingEnabled(true)` in `MainActivity.onCreate` (debug builds only, never release; `BuildConfig` isn't enabled in this project).
- Screenshot: `adb exec-out screencap -p > screen.png`. Recording: `adb shell screenrecord /sdcard/r.mp4` then `adb pull /sdcard/r.mp4`.
- Taps and typing: `adb shell input tap X Y`, `adb shell input text …`. Tell the owner not to use the phone while you drive it.
- Logs: `adb logcat | grep -i -E "chromium|spectra"`.

## Releasing

Releases are automatic: pushing to `main` with a new number in `VERSION` makes the Release workflow build, sign, verify and publish. Pushes that don't change `VERSION` don't release anything, so you can push work in progress safely.

Checklist:
1. `VERSION` → new number (for example `1.0.13`)
2. `APP_VERSION` in `web/js/app.js` → same number
3. `CACHE` in `web/sw.js` → `spectra-1.0.13`, and add any new JS module to `SHELL`
4. Release notes in `.github/release-notes/v1.0.13.md`, written for the owner (follow the existing ones: what changed, with the numbers explained; then the Verify block with the certificate)
5. Commit and push to `main`, then watch the **Release** and **CI** runs in GitHub Actions.

- `versionCode` = major×10000 + minor×100 + patch.
- Signing secrets live only in the GitHub `release` environment (`SPECTRA_KEYSTORE_BASE64`, `SPECTRA_KEYSTORE_PASSWORD`). The keystore is kept privately by the owner. Never ask for it, and never commit `*.jks` or `keystore.properties`.
- Releases are published as `Spectra.apk` and `Spectra-X.Y.Z.apk` with `SHA256SUMS.txt`. After a release, give the owner the install steps: open https://github.com/m0n0t0ne0ne/spectra/releases/latest on the phone → **Assets** → **Spectra.apk** → **Open** → **Update**. Data stays. Then check **Targets** → bottom of the screen shows the new version.
- See `RELEASING.md` for the full signing setup.
