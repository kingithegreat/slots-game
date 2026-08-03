# Store assets — Pokie Palace

| File | Play Console field | Spec | Status |
|---|---|---|---|
| `icon-512.png` | App icon | 512×512 PNG, ≤1MB | ✅ generated 2026-08-04 |
| `feature-graphic.png` | Feature graphic | 1024×500 PNG | ✅ generated 2026-07-24 |
| `screenshots/*.png` | Phone screenshots | 5 real gameplay frames | ✅ |

## 2026-08-04 — the launcher icon was still the Capacitor scaffold

Until this date the app's `ic_launcher` at every density was the **stock
Capacitor/Android template mark** (blue crossed arrows on a grid) — the same
Play quality problem Nova Core had before 2026-07-24. It would have shipped
to the Play Store looking like an unfinished template app.

Replaced with a real Pokie Palace mark: gold slot machine, triple-7 reels,
marquee lights, lever and coins on the game's deep navy/gold palette (drawn
from `feature-graphic.png` so the listing reads as one brand). Regenerated:

- `android/.../mipmap-*/ic_launcher.png` (48–192px, rounded square)
- `android/.../mipmap-*/ic_launcher_round.png` (circular)
- `android/.../mipmap-*/ic_launcher_foreground.png` (adaptive, content in safe zone)
- `values/ic_launcher_background.xml` → `#131228` (was scaffold white)
- `icon-512.png` (this folder — the Play listing icon)

Source of truth: the SVG lives in the portfolio tooling session; regenerate by
re-running the icon script or ask Claude.
