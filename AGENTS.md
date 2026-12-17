# AGENTS.md — `LuneServer/lune-brand` (Visual Identity & Design System)

This document describes the architecture, asset inventory, brand rules, and downstream sync workflow for **Lune Brand** (`github.com/LuneServer/lune-brand`).

> **Workflow:**
> - **Keep `main` clean; work in branches or isolated worktrees.** Never commit directly to `main`. Branch from `origin/main` as `<type>/<short-topic>` (preferably in an isolated worktree for parallel tasks) and delete the branch/worktree once merged.
> - Do not merge, rebase onto, or push unless the user asks.

> **Maintenance Rule:** Whenever you add, rename, or modify logos, icons, color tokens, glass/ambient materials, typography rules, radii, or motion curves in this repository, update [`BRAND.md`](BRAND.md) and [`DESIGN.md`](DESIGN.md) and keep `tokens.css` and `tokens.json` strictly in sync. Only update `AGENTS.md` when asset paths, token structure, or downstream sync rules change. Remember to propagate updates to downstream consumers (`lune/web`, `lune`, `lune-apple`, and `lune-android`).

---

## 1. Lune Platform Ecosystem

`lune-brand` is the **single source of truth** for visual identity and the **"The Screen-Lit Room"** design system across all Lune repositories:

| Repo | Local Path | How It Consumes `lune-brand` |
|---|---|---|
| **`LuneServer/lune-brand`** (this repo) | `../lune-brand` | Canonical brand spec (`BRAND.md`), Impeccable design system (`DESIGN.md`) and product context (`PRODUCT.md`), design tokens (`tokens.css`, `tokens.json`), vector marks (`svg/`), and raster icons (`png/`). |
| **`LuneServer/lune`** | `../lune` | Web client (`web/`) copies `tokens.css` -> `web/src/tokens.css`, mirrors semantic palette colors in `web/src/index.css` (`@theme`), references `DESIGN.md`, and copies `svg/lune-mark*.svg` & `svg/lune-favicon.svg` -> `web/public/`; server uses the canonical brand name & tagline (*"Your universe. Your media."*) in `GET /api/v1/system/info`. |
| **`LuneServer/lune-apple`** | `../lune-apple` | Consumes `tokens.json`, `DESIGN.md` rules, and `svg/` geometry (via `Scripts/generate_brand_assets.swift`), mapping glass materials to native Apple Liquid Glass. |
| **`LuneServer/lune-android`** | `../lune-android` | Consumes `tokens.json`, `DESIGN.md` rules, and `svg/` / `png/` assets for Android TV and mobile surfaces. |

---

## 2. Repository Layout

```text
lune-brand/
├── BRAND.md                        # Visual Identity Specification (v3.0 — "The Screen-Lit Room")
├── DESIGN.md                       # Canonical Impeccable Design System (frontmatter + full Screen-Lit Room spec)
├── PRODUCT.md                      # Canonical Impeccable product context (users, positioning, principles) for all clients
├── tokens.css                      # CSS custom properties (--lune-*) for dark default, light mode & cinema dark scope
├── tokens.json                     # W3C Design Tokens format (palette, semantic, typography, radii, spacing, materials, elevation, motion)
├── svg/
│   ├── lune-mark.svg               # Primary Horizon mark (Lunar Silver gradient, dark UI)
│   ├── lune-mark-light.svg         # Primary Horizon mark (Graphite-to-Obsidian gradient, light UI)
│   ├── lune-favicon.svg            # Optically adjusted mark for 16-32px favicons
│   ├── lune-app-icon.svg           # Scalable pre-rounded app icon
│   ├── lune-avatar.svg             # Full-bleed unmasked square avatar (GitHub, iOS, adaptive icons)
│   ├── lune-lockup-dark.svg        # Horizontal mark + wordmark for dark surfaces
│   ├── lune-lockup-light.svg       # Horizontal mark + wordmark for light surfaces
│   ├── lune-mark-mono-light.svg    # 1-color light mark for dark surfaces / watermarks
│   └── lune-mark-mono-dark.svg     # 1-color dark mark for light surfaces / stamps
└── png/
    ├── lune-app-icon-1024.png      # Pre-rounded raster app icons (web, PWA, Unraid)
    ├── lune-app-icon-512.png
    ├── lune-app-icon-192.png
    ├── lune-avatar-1024.png        # Full-bleed square raster avatars
    └── lune-avatar-512.png
```

---

## 3. Core Brand & Design Invariants

### Brand Identity
- **Name:** `Lune`
- **Tagline:** *Your universe. Your media.*
- **North Star:** **The Screen-Lit Room** — neutral obsidian surfaces, adaptive floating glass chrome over pictures, opaque Graphite surfaces on canvas, and uniform neo-grotesque typography so media artwork carries every hue.

### Horizon Mark Rules
- Depicts a serene moon rising above a widescreen horizon with three progressively tapering reflection bars in a Lunar Silver-to-White gradient (Graphite-to-Obsidian on light surfaces).
- **Clearspace:** Maintain at least **25% of mark height** on all sides.
- **Minimum size:** `16px` (`lune-favicon.svg`) or `20px` (`lune-mark.svg`).
- **Prohibited modifications:** Never rotate the mark, add drop-shadow glow filters behind the wordmark, or combine the mark with play buttons or film-strip icons.

### Color, Material & Accessibility System
- Neutral dark mode (`#09090B` Obsidian) is the primary product canvas; light theme is supported via `[data-theme="light"]`, while copy over artwork always keeps explicit dark-theme cinema contrast (`#06070E` Scrim Ink).
- **Palette anchors:**
  - Surfaces: Obsidian `#09090B` (canvas), Graphite `#141417` (surface), Charcoal `#1E1E22` (elevated), Hairline `#2C2C31` (structural border)
  - Text: Lunar Silver `#F5F5F7` (primary), Silver Muted `#A1A1A6` (secondary), Silver Subtle `#7C7C82` (muted), Daylight Ink `#1D1D1F` (light primary/tone)
  - Accents: Pure White `#FFFFFF` (primary CTA pill with `#0C0D12` Pill Ink & `#E5E5EA` Pill Hover — one per context), Lunar Blue `#64D2FF` / `#0071E3` (live server activity & telemetry only — never decorative)
  - Status tones: Healthy `#30D158`, Warning `#F5C451`, Danger `#FF6961`
- **Glass discipline:** Glass (`42%` control / `58%` nav, `blur(24px) saturate(1.7)`) is strictly for controls and navigation floating over pictures, video, or ambient wash — never on canvas content panels, cards, or form fields.
- Any new or adjusted color token must meet WCAG AA contrast (`≥ 4.5:1` for normal text, labels, and placeholders) against its intended surface.

### Typography
- **Uniform UI & Display:** `-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif` (Inter bundled locally; no third-party fonts).
- **Tight Display Rule:** `26px+` titles are bold (`700`) with `-0.025em` to `-0.035em` tracking; uppercase tracked `11px` labels are restricted to group headers inside rails, sheets, and menus (never kickers above headings).
- **Metadata & Numerals:** Keep the same sans-serif with `tabular-nums` across rating chips, technical specs (`4K`, `HDR`, `DUAL`), durations, episode numbers, and media specs.
- **Monospace (Admin Only):** System monospace (`ui-monospace, 'SF Mono', Menlo, monospace`) is reserved strictly for raw file paths, invite URLs, IP addresses, and audit payloads in the Admin Console.

---

## 4. Change & Downstream Sync Checklist

Whenever updating assets, tokens, or design rules in `lune-brand`:

1. **Keep token formats & docs synchronized:** Update `tokens.css`, `tokens.json`, `BRAND.md`, and `DESIGN.md` together.
2. **Validate `tokens.json`:** Ensure valid JSON matching W3C Design Tokens conventions without breaking existing token paths (`color.palette.*`, `color.semantic.*`, `typography.*`, `radius.*`).
3. **Keep raster exports synchronized:** If `svg/lune-app-icon.svg` or `svg/lune-avatar.svg` changes, regenerate all corresponding sizes in `png/` (`1024`, `512`, `192`).
4. **Propagate to `../lune/web`:** On a task branch/worktree in `../lune`:
   - Copy `tokens.css` -> `../lune/web/src/tokens.css` and update `@theme` colors in `../lune/web/src/index.css` if palette hexes changed.
   - `DESIGN.md` and `PRODUCT.md` live only in this repo; `../lune` keeps no copies, so update them here rather than downstream.
   - Copy updated `svg/lune-mark.svg` -> `../lune/web/public/lune-mark.svg`, `svg/lune-mark-light.svg` -> `../lune/web/public/lune-mark-light.svg`, and `svg/lune-favicon.svg` -> `../lune/web/public/favicon.svg`.
5. **Check `../lune` & native client references:** Preserve stable filenames referenced externally (e.g., `png/lune-avatar-512.png` used in `../lune/deploy/unraid/lune.xml`) and keep `lune-apple` / `lune-android` token lookups compatible.
6. **Update this `AGENTS.md`:** Document any added asset variants, token categories, or new consumer repositories.
