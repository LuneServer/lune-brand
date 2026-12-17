# Lune — Visual Identity Specification (v3.0)

**Brand:** Lune  
**Tagline:** *Your universe. Your media.*  
**Creative North Star:** **The Screen-Lit Room** — neutral obsidian surfaces, adaptive floating glass chrome, and uniform neo-grotesque typography so media artwork carries every hue on screen.

> For the full component recipes, layout dimensions, and Impeccable-compatible design system draft, see **[`DESIGN.md`](DESIGN.md)**. Machine-readable tokens live in **[`tokens.css`](tokens.css)** and **[`tokens.json`](tokens.json)**.

---

## 1. Logo System (Horizon Mark)

The **Horizon** mark depicts a serene moon rising above a widescreen horizon with three progressively tapering reflection bars, rendered in a refined Lunar Silver-to-White metallic gradient (and Graphite-to-Obsidian on light surfaces).

| Asset | File | Intended Use |
|---|---|---|
| Primary Mark (Dark) | [lune-mark.svg](svg/lune-mark.svg) | Web headers, hero branding, dark UI |
| Primary Mark (Light) | [lune-mark-light.svg](svg/lune-mark-light.svg) | Web headers, hero branding, light UI |
| App Icon (SVG) | [lune-app-icon.svg](svg/lune-app-icon.svg) | Scalable pre-rounded app icon |
| App Icon (PNG) | [lune-app-icon-1024.png](png/lune-app-icon-1024.png) (`512`, `192`) | Pre-rounded raster app icons (web, PWA, Unraid) |
| Full-Bleed Square Avatar (SVG & PNG) | [lune-avatar.svg](svg/lune-avatar.svg) · [lune-avatar-1024.png](png/lune-avatar-1024.png) (`512`) | Unmasked square for GitHub orgs, iOS, and adaptive icon crops |
| Favicon (Optical Small) | [lune-favicon.svg](svg/lune-favicon.svg) | Browser tabs (16–32px); slightly thicker reflection bars & higher lower-bar opacity for crisp subpixel rendering |
| Horizontal Lockup (Dark) | [lune-lockup-dark.svg](svg/lune-lockup-dark.svg) | Navigation bars, docs, README dark mode |
| Horizontal Lockup (Light) | [lune-lockup-light.svg](svg/lune-lockup-light.svg) | Light documentation, print, README light mode |
| Mono Light | [lune-mark-mono-light.svg](svg/lune-mark-mono-light.svg) | 1-colour dark surfaces, watermarks |
| Mono Dark | [lune-mark-mono-dark.svg](svg/lune-mark-mono-dark.svg) | 1-colour light surfaces, stamps |

### Clearspace & Minimum Size
- Maintain clearspace equal to at least **25% of the mark height** on all sides.
- Minimum rendered size: **16px** (`lune-favicon.svg`) or **20px** (`lune-mark.svg`).
- Do not rotate the mark, add drop-shadow glow filters behind the wordmark, or combine with play buttons / film icons.

---

## 2. Colour System

Defined in [tokens.css](tokens.css) and [tokens.json](tokens.json). Neutral dark mode (`#09090B`) is the primary product canvas so posters, stills, and backdrops provide all ambient colour. Light theme swaps the canvas and ink while keeping copy on artwork cinema-dark (`data-theme="dark"` scoped locally).

| Token | Dark Hex | Light Hex | Role | Dark Contrast vs `#09090B` |
|---|---|---|---|---|
| Obsidian Canvas | `#09090B` | `#F5F5F7` | Primary canvas & base under ambient wash | — |
| Graphite Surface | `#141417` | `#FFFFFF` | Opaque cards, sheets, panels; mixed into glass (`42%` / `58%` / `84%` dark, `92%` light) | 1.1:1 |
| Charcoal Elevated | `#1E1E22` | `#E8E8ED` | Elevated hover states, placeholders, pre-load stage fill | 1.3:1 |
| Hairline | `#2C2C31` | `#D2D2D7` | Structural dividers & borders | 1.6:1 |
| Pure White | `#FFFFFF` | `#1D1D1F` (canvas) / `#FFFFFF` (on art) | Primary pill CTA fill & progress bars | 19.8:1 (AAA) |
| Pill Hover | `#E5E5EA` | `#333336` (canvas) / `#E5E5EA` (on art) | Primary pill hover fill | 16.0:1 (AAA) |
| Pill Ink | `#0C0D12` | `#0C0D12` | Label, icon, and resume-progress track inside white pills; label on danger fills in dark mode | — |
| Scrim Ink | `#06070E` | `#06070E` | Faintly cool near-black base of eased cinema scrims on artwork | — |
| Lunar Silver | `#F5F5F7` | `#1D1D1F` | Primary text, active nav labels, wordmark | 18.2:1 (AAA) |
| Silver Muted | `#A1A1A6` | `#515154` | Secondary copy, metadata, readable placeholders | 7.6:1 (AAA) |
| Silver Subtle | `#7C7C82` | `#6E6E73` | Captions, rail group labels, meta-line separators | 4.8:1 (AA) |
| Lunar Blue | `#64D2FF` | `#0071E3` | **Live server activity & telemetry only** (scanning, active Watch Together, stream telemetry) | 11.7:1 (AAA) |
| Healthy | `#30D158` | `#157A37` | Service/node healthy & active state | 10.1:1 (AAA) |
| Warning | `#F5C451` | `#945800` | Degraded / attention state | 12.1:1 (AAA) |
| Danger | `#FF6961` | `#D93025` | Auth failure / blocked / destructive error / favorite heart (`--lune-text-on-danger`: `#0C0D12` dark / `#FFFFFF` light) | 7.2:1 (AAA) |

Adaptive hairlines, hover fills, and focus rings derive from `--lune-tone` (`#FFFFFF` dark, `#1D1D1F` light) at low alpha: `5%`–`8%` tonal resting fill, `6%` hover fill, `8%` subtle hairline, `12%` active fill / control glass inner highlight, `14%` glass border / tonal hover, `20%` Switch off track, `55%` focus ring.

---

## 3. Typography

- **Uniform Interface & Display:** Native system neo-grotesque with self-hosted `Inter` cross-platform fallback (`-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif`). Never load third-party fonts.
- **OpenType Features:** Enable Inter alternate glyphs (`'cv02', 'cv03', 'cv04', 'cv11'`) globally on UI copy.
- **Hierarchy & Tight Display Rule:** Anything `26px` or larger is bold (`700`) with negative tracking between `-0.025em` and `-0.04em` (`-0.04em` for page titles and title heroes, `-0.035em` for stage and player). Nothing under `18px` is tracked tighter than `-0.02em`. Every heading, label, button, and tab is sentence case.
  - **Display:** `54px` (`48px` sm, `30px` phone) / `700` / `1.04` / `-0.035em` — focused hero/stage titles and player display titles (clamped titles carry `0.16em` bottom padding so descenders never clip).
  - **Page title:** `44px` (`34px` phone) / `700` / `1`–`1.02` / `-0.04em` — top-left page titles (Library, My List, Collections, Requests, Search/Discover, Console sections).
  - **Headline:** `32px` (`26px` phone) / `700` / `1.25` / `-0.025em` — Home queue title, pairing and two-factor screens (`22px` for dialogs and lobbies).
  - **Title:** `18px` / `600` / `1.55` / `-0.02em` — section and row headings.
  - **Panel title:** `17px` / `600` / `1.4` / `-0.01em` — Console and Settings group titles.
  - **Button:** `15px` / `600` / `1.0` — primary and glass pill labels (`14px` semibold for tonal and bar pills).
  - **Body:** `14px` / `400` / `1.43` — nav items, menu copy, metadata (`tabular-nums`).
  - **Label:** `11px` / `600` / `1.45` / `+0.06em` uppercase — **strictly for group headers inside rails, sheets, menus, modal sections, and player panels; never as kickers or eyebrows above page/section headings.**
- **Monospace (Admin & Utility Modals Only):** System monospace (`ui-monospace, 'SF Mono', Menlo, monospace`) is reserved strictly for raw file paths, keys, codecs, invite URLs, IP addresses, and audit payloads in the Admin Console and utility modals.

---

## 4. Creative North Star & Named Rules

Lune is **"The Screen-Lit Room"** — a dark room lit only by what is playing or in focus. Every client (Web, Apple, Android) shares thirteen governing rules:

1. **The Artwork Leads Rule:** Chrome never adds decorative colour. Every hue comes from artwork or a functional status token.
2. **The Live Blue Rule:** Lunar Blue (`#64D2FF` / `#0071E3`) strictly signals live server activity or telemetry (library scanning, live Watch Together invites/sync, active streams in Now playing, the `live` status dot). Never decorative, never on a primary button.
3. **The Tight Display Rule:** Bold (`700`) with `-0.025em` to `-0.04em` tracking at `26px+`; never tighter than `-0.02em` below `18px`.
4. **The Descender Room Rule:** Clamped multi-line display titles at `1.04`–`1.06` line-height carry `0.16em` of bottom padding so overflow clipping never shaves descenders off the last line.
5. **The Nothing Twice Rule:** A title appears once per viewer page; rows deduplicate against everything above them (matching episodes to their series).
6. **The Floating Chrome Rule:** Navigation floats inset over the room (`12px` inset glass rail on desktop/tablet, `64px` floating glass tab pill on phones). Never a full-width top navigation bar.
7. **The Glass Over Pictures Rule:** Translucent glass exists **only** where chrome floats (rail, tab pill, menus, popovers, toasts, Console save bar) or where controls/cards sit over artwork, video, or ambient wash. Content panels, cards, modals, and form fields on canvas are opaque `bg-surface`.
8. **The Cinema Copy Rule:** Text laid on artwork always uses dark-scoped cinema-light ink over an eased Scrim Ink gradient, in both dark and light app themes.
9. **The One White Pill Rule:** At most one solid primary pill per viewport/context (the action the viewer came to do: Play, Resume, View series, Save). Secondary actions are glass, tonal, or plain.
10. **The Undo, Not Confirm Rule:** Reversible removals happen immediately with a 5-second Undo toast; confirmation dialogs are reserved for irreversible actions.
11. **The Quiet Size, Full Reach Rule:** Controls may be drawn smaller than `44px` (`36px` chips/tabs, `40px` bar pills, `32px` toggle segments, `24px` switches), but every touch target extends to at least `44×44px` without visually growing (`.lune-hit` on web).
12. **The Dot Plus Words Rule:** Status is a coloured `10px` dot paired beside words; the dot alone never carries meaning, and only the live dot is Lunar Blue.
13. **The Still Room Rule:** Under `prefers-reduced-motion: reduce`, glides jump, ambient washes swap, preview pictures dissolve in `200ms` with no hold, settle animations disable, posters do not lift, and spinners/pulses respect reduced motion.

---

## 5. Materials, Shape & Motion

### Glass, Ambient Wash & Scrims
- **Control Glass:** `42%` surface fill, `1px` `tone/14%` border, `inset 0 1px 0 tone/12%`, `blur(24px) saturate(1.7)` — buttons, arrows, chips, library preview, Console save bar, and OSD pills over pictures.
- **Navigation Glass:** `58%` surface fill, `1px` `tone/14%` border, `inset 0 1px 0 tone/10%`, `blur(24px) saturate(1.7)` — floating rail, phone tab pill, toasts, detail menus, and player panels.
- **Popover Glass:** `84%` dark (`92%` light) surface fill, `1px` `tone/14%` border, `blur(28px) saturate(1.7)`, popover shadow — account and notification menus floating over posters.
- **Ambient Wash:** Focused artwork scaled to `124%`, `blur(80px) saturate(1.6)`, `85%` opacity (`60%` light), behind a canvas veil (`38% → 62% → 80%` dark; `55% → 78% → 90%` light), cross-fading layer over layer in `700ms` (`cubic-bezier(0.4, 0, 0.2, 1)`).
- **Opaque Canvas Surfaces:** `bg-surface` (`#141417` dark / `#FFFFFF` light) with `1px` subtle border and `24px` corners for sheets, modals, forms, and insights/console panels.

### Radius Ladder
| Token | Value | Use |
|---|---|---|
| `chip` | `4px` | Small rating badges & technical spec chips |
| `sm` | `8px` | Compact thumbnails, inline pills |
| `control` / `md` | `12px` | Nav rows, menu items, form fields |
| `poster` / `lg` | `16px` | Poster wall artwork cards |
| `still` | `20px` | Episode and extra still cards |
| `sheet` | `24px` | Bottom sheets, modals, phone featured cards, canvas panels |
| `rail` | `26px` | Floating navigation rail (nests inside `28px` card language) |
| `card` | `28px` | Featured stage cards & detail/library preview cards |
| `pill` | `9999px` | Primary/secondary buttons, filter chips, tab pills, switches, toasts, save bar |

### Motion
- **Stage glide:** `cubic-bezier(0.22, 1, 0.36, 1)` (`620ms` cards, `520ms` copy settle with `140ms` delay).
- **Ambient cross-fade:** `cubic-bezier(0.4, 0, 0.2, 1)` (`700ms` per stacked wash layer).
- **Preview cross-fade & settle:** `650ms` picture cross-fade (`cubic-bezier(0.4, 0, 0.2, 1)`) with `160ms` hold on the leaving layer (`200ms` dissolve with no hold under reduced motion); copy settles over `380ms` with `cubic-bezier(0.16, 1, 0.3, 1)` from `6px` below.
- **UI standard:** `180ms ease` (hover fills, focus, theme transitions).
- **Undo window:** `5000ms`.

---

## 6. Navigation & Accessibility Floor

- **Sidebar Grouping:** Top group (`Home`, `My List`, `History`, `Watch Together`, `Collections`), then `Libraries` ordered by kind (`Movies` → `TV Shows` → `Anime`, alphabetical within each), `Discover` (`Requests`), and footer (`Console` for admins, notifications, account menu housing `Pair a device`). **History** (personal insights) stays separate from **My List** (future watch queue).
- **Icon Semantics:** Movies uses a clapperboard, Anime uses a flower (never sparkles), Collections uses stacked cards; the active route draws with a heavier icon weight.
- **Accessibility Floor:** WCAG AA `≥ 4.5:1` contrast for all readable text, labels, placeholders, and deltas (use `Silver Muted` rather than `Silver Subtle` where legibility matters, and the calibrated light status tokens `#157A37` / `#945800` / `#D93025` on light canvas); `44×44px` minimum interactive touch targets everywhere (extending hit areas via `.lune-hit` on compact controls); full keyboard/WAI-ARIA support on tablists, radiogroups, and menus; `16px` (`text-base`) inputs on phones to prevent iOS Safari zoom.
