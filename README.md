# Color Sort Mania

A 100% offline native Android (Kotlin + Jetpack Compose) 4-mode color-sorting puzzle game with 8 bespoke procedural Canvas skins, deterministic level generation, canonical solver, procedural Web-Audio-style SFX, haptics, and a production-ready `GameBridge` ad contract.

## Modes & Skins (4 × 2 = 8 Themes)

| Mode | Skin 0 (Free) | Skin 1 (300 coins or Ad) | Rules |
| :--- | :--- | :--- | :--- |
| **Classic Ball Sort** | Glossy Marbles | Candy Pop | 4-slot tubes; tap to lift & arc-drop matching top balls |
| **Water Sort** | Neon Lab | Fresh Juice | Pours all contiguous matching top layers with wavy meniscus & stream |
| **Mystery Sort** | Royal Gems | Galaxy Orbs | Non-top slots start concealed as `?` tiles and flip-reveal when exposed |
| **Time Rush** | Arcade Neon | Gold Rush | Countdown clock; completing a tube awards `+3s` + combo badge |

Color-Blind Mode renders a unique high-contrast geometric symbol centered on every item across all 8 skins.

## Configuration (`app/src/main/java/com/example/game/Config.kt`)

All tunables live in `GameConfig`:
- `ITEM_COLORS` (12 high-contrast colors + `SymbolType`)
- `difficultyFor(modeIndex, level)` (Level 1: 3 colors + 2 empty → ramps to 12 colors + 2 empty)
- `COIN_REWARDS` (first clear base + star bonus, 20% anti-farm replay ratio, daily +50 / x3)
- `COIN_COSTS` (skin unlock 300, undo pack 60, hint 40, extra tube 120, time extend 80)
- `AD_DEFAULTS` & `SOLVER_LIMITS` (`MAX_STATES = 150_000`, LRU cache)

## Persistence

Single `SharedPreferences` key `csm_save_v1` storing versioned JSON matching the exact schema with automatic corruption recovery via `SaveCodec`.

## GameBridge Integration (`app/src/main/java/com/example/game/GameBridge.kt`)

`GameBridge` exposes `isNative`, `config`, `bannerHeightDp`, `showBanner()`, `hideBanner()`, `showInterstitial()`, `showRewarded()`, and `exitApp()`.
- In offline/preview mode, `MockGameBridge` provides a 60dp bottom test banner, a 2s-gated interstitial overlay, and a 3s rewarded countdown overlay.
- `InterstitialGate` enforces all 5 gating rules (`adsEnabled`, `completedLevel >= firstInterstitialLevel`, `winCounter % interstitialEvery == 0`, minimum time gap, and not immediately after a rewarded ad).
- Setting `adsEnabled = false` hides all rewarded ad buttons and enables coin fallbacks everywhere.

## Runtime Guarantees

- Zero `INTERNET` permission in `AndroidManifest.xml` — 100% offline.
- Procedural PCM audio (`SoundEngine`) and Canvas 2D rendering (`SkinRenderer`).
- Verified solvability tests for Levels 1..50 across all 4 modes in `ColorSortTest.kt`.
