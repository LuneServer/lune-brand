<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./svg/lune-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./svg/lune-lockup-light.svg" />
    <img src="./svg/lune-lockup-dark.svg" alt="Lune" width="216" />
  </picture>

  <p><strong>Visual Identity, Horizon Marks &amp; "The Screen-Lit Room" Design System</strong></p>
  <p>The single source of truth for Lune's visual system across server, web, Apple, Android, and Unraid.</p>

  <p>
    <a href="BRAND.md"><img src="https://img.shields.io/badge/Brand_Spec-v3.0-F5F5F7?style=flat-square&labelColor=09090B" alt="Brand Spec v3.0" height="20" /></a>
    <a href="DESIGN.md"><img src="https://img.shields.io/badge/Design_System-DESIGN.md-F5F5F7?style=flat-square&labelColor=09090B" alt="Design System" height="20" /></a>
    <a href="tokens.css"><img src="https://img.shields.io/badge/CSS_Tokens-tokens.css-64D2FF?style=flat-square&labelColor=09090B" alt="CSS Tokens" height="20" /></a>
    <a href="tokens.json"><img src="https://img.shields.io/badge/W3C_Tokens-tokens.json-A1A1A6?style=flat-square&labelColor=09090B" alt="W3C Design Tokens" height="20" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Brand_Assets-141417?style=flat-square&labelColor=09090B" alt="License" height="20" /></a>
  </p>

  <p>
    <a href="BRAND.md"><strong>Brand Spec</strong></a> ·
    <a href="DESIGN.md"><strong>Design System</strong></a> ·
    <a href="PRODUCT.md"><strong>Product Context</strong></a> ·
    <a href="https://github.com/LuneServer/lune"><strong>Lune Server &amp; Web</strong></a> ·
    <a href="https://github.com/LuneServer/lune-apple"><strong>Apple</strong></a> ·
    <a href="https://github.com/LuneServer/lune-android"><strong>Android</strong></a>
  </p>
</div>

---

## Creative North Star: "The Screen-Lit Room"

Lune is a dark room lit by whatever is on the screen. The artwork carries every colour; everything else is neutral obsidian, silver typography, opaque Graphite panels, and floating glass chrome that only appears where controls or navigation sit over pictures.

See **[`DESIGN.md`](DESIGN.md)** for the full design system (named rules, glass & ambient wash recipes, radius ladder, components, and motion curves), **[`PRODUCT.md`](PRODUCT.md)** for the product context every client designs against (users, positioning, principles), and **[`BRAND.md`](BRAND.md)** for Horizon mark clearspace and brand identity rules.

---

## Horizon Mark & Assets

The Lune Horizon mark depicts a moon rising above a widescreen horizon with three progressively tapering reflection bars.

| Asset | Preview | Usage |
|---|---|---|
| [`svg/lune-mark.svg`](svg/lune-mark.svg) | <img src="./svg/lune-mark.svg" alt="Horizon Mark (Dark)" width="40" /> | Primary Horizon mark for dark UI surfaces |
| [`svg/lune-mark-light.svg`](svg/lune-mark-light.svg) | <img src="./svg/lune-mark-light.svg" alt="Horizon Mark (Light)" width="40" /> | Primary Horizon mark for light UI surfaces |
| [`svg/lune-favicon.svg`](svg/lune-favicon.svg) | <img src="./svg/lune-favicon.svg" alt="Favicon" width="32" /> | Optically adjusted mark for 16–32px browser favicons |
| [`svg/lune-app-icon.svg`](svg/lune-app-icon.svg) | <img src="./svg/lune-app-icon.svg" alt="App Icon" width="40" /> | Pre-rounded app icon (raster exports in `png/` at `1024`, `512`, `192`) |
| [`svg/lune-avatar.svg`](svg/lune-avatar.svg) | <img src="./svg/lune-avatar.svg" alt="Avatar" width="40" /> | Full-bleed square avatar for GitHub, iOS & Unraid (`png/lune-avatar-512.png`, `1024`) |
| [`svg/lune-lockup-dark.svg`](svg/lune-lockup-dark.svg) | <img src="./svg/lune-lockup-dark.svg" alt="Dark Lockup" height="32" /> | Horizontal mark + wordmark for dark surfaces |
| [`svg/lune-lockup-light.svg`](svg/lune-lockup-light.svg) | <img src="./svg/lune-lockup-light.svg" alt="Light Lockup" height="32" /> | Horizontal mark + wordmark for light surfaces |
| [`svg/lune-mark-mono-light.svg`](svg/lune-mark-mono-light.svg) / [`mono-dark`](svg/lune-mark-mono-dark.svg) | <img src="./svg/lune-mark-mono-light.svg" alt="Mono Light" width="32" /> <img src="./svg/lune-mark-mono-dark.svg" alt="Mono Dark" width="32" /> | Single-color marks for watermarks & stamps |

---

## Color Palette

Lune uses calm, neutral obsidian surfaces and monochrome Lunar Silver chrome so media artwork carries the colour.

| Role | CSS Token | Dark Hex | Light Hex | Usage |
|---|---|---|---|---|
| **Canvas** | `--lune-bg-canvas` | `#09090B` | `#F5F5F7` | Primary Obsidian application background |
| **Surface** | `--lune-bg-surface` | `#141417` | `#FFFFFF` | Opaque Graphite panels, sheets, and glass base (`42%` / `58%`) |
| **Elevated** | `--lune-bg-elevated` | `#1E1E22` | `#E8E8ED` | Charcoal hover states and pre-load stage card fill |
| **Hairline** | `--lune-hairline` | `#2C2C31` | `#D2D2D7` | Structural dividers and borders |
| **Primary Ink** | `--lune-text-primary` | `#F5F5F7` | `#1D1D1F` | Lunar Silver primary text |
| **Secondary Ink** | `--lune-text-secondary` | `#A1A1A6` | `#515154` | Supporting copy, metadata, and readable placeholders |
| **Primary Pill** | `--lune-accent-primary` | `#FFFFFF` | `#1D1D1F` | Primary CTA fill (`#FFFFFF` + `#0C0D12` ink on artwork) |
| **Live Telemetry** | `--lune-accent-telemetry` | `#64D2FF` | `#0071E3` | Live server activity & stream telemetry only |
| **Healthy / Warn / Danger** | `--lune-status-healthy` / `warning` / `danger` | `#30D158` / `#F5C451` / `#FF6961` | `#157A37` / `#945800` / `#D93025` | Status & alert tones |

See [`BRAND.md`](BRAND.md) and [`DESIGN.md`](DESIGN.md) for glass recipes, ambient wash, radius ladder (`4 / 12 / 16 / 24 / 26 / 28 / pill`), typography scale, motion curves, and usage rules.

---

## Design Tokens

- **Web / CSS:** [`tokens.css`](tokens.css) provides `--lune-*` CSS custom properties for dark default, `[data-theme="light"]`, `prefers-color-scheme: light`, and explicit `[data-theme="dark"]` cinema scopes.
- **Native / Cross-Platform:** [`tokens.json`](tokens.json) provides W3C Design Tokens format for native clients (`lune-apple`, `lune-android`) and tooling.
- **Impeccable Design Draft:** [`DESIGN.md`](DESIGN.md) provides the structured frontmatter and narrative design system contract shared across agents and repos.
- **Impeccable Product Context:** [`PRODUCT.md`](PRODUCT.md) records who Lune is for, what it promises, and the principles behind design decisions on every client.

---

## License

See [LICENSE](LICENSE) for brand asset and design token licensing terms.
