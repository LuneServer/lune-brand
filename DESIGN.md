---
name: Lune
description: Self-hosted media server whose clients let the artwork carry the colour while floating glass chrome stays out of its way.
colors:
  obsidian-canvas: "#09090b"
  graphite-surface: "#141417"
  charcoal-elevated: "#1e1e22"
  lunar-silver: "#f5f5f7"
  silver-muted: "#a1a1a6"
  silver-subtle: "#7c7c82"
  pure-white: "#ffffff"
  pill-hover: "#e5e5ea"
  pill-ink: "#0c0d12"
  daylight-ink: "#1d1d1f"
  scrim-ink: "#06070e"
  lunar-blue: "#64d2ff"
  healthy-green: "#30d158"
  warning-amber: "#f5c451"
  danger-coral: "#ff6961"
typography:
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "54px"
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 600
    lineHeight: 1.55
    letterSpacing: "-0.02em"
  button:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.43
    fontFeature: "'cv02', 'cv03', 'cv04', 'cv11'"
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Segoe UI', system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.45
    letterSpacing: "0.06em"
rounded:
  chip: "4px"
  control: "12px"
  poster: "16px"
  sheet: "24px"
  rail: "26px"
  card: "28px"
  pill: "9999px"
spacing:
  rail-inset: "12px"
  gutter-phone: "16px"
  gutter-tablet: "24px"
  gutter-desktop: "48px"
  row-gap: "40px"
  page-max: "1600px"
components:
  button-primary:
    backgroundColor: "{colors.pure-white}"
    textColor: "{colors.pill-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    height: "48px"
    padding: "0 24px 0 20px"
  button-primary-hover:
    backgroundColor: "{colors.pill-hover}"
  button-glass:
    backgroundColor: "rgba(20, 20, 23, 0.42)"
    textColor: "{colors.lunar-silver}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    height: "48px"
    padding: "0 20px"
  button-glass-icon:
    backgroundColor: "rgba(20, 20, 23, 0.42)"
    textColor: "{colors.lunar-silver}"
    rounded: "{rounded.pill}"
    size: "44px"
  stage-card:
    backgroundColor: "{colors.charcoal-elevated}"
    textColor: "{colors.lunar-silver}"
    typography: "{typography.display}"
    rounded: "{rounded.card}"
    width: "min(900px, 64cqw)"
  nav-rail:
    backgroundColor: "rgba(20, 20, 23, 0.58)"
    rounded: "{rounded.rail}"
    width: "256px"
    padding: "16px 12px"
  nav-item:
    textColor: "{colors.silver-muted}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    height: "40px"
    padding: "0 12px"
  nav-item-active:
    backgroundColor: "rgba(255, 255, 255, 0.12)"
    textColor: "{colors.lunar-silver}"
  tab-bar:
    backgroundColor: "rgba(20, 20, 23, 0.58)"
    rounded: "{rounded.pill}"
    height: "64px"
    padding: "6px"
  toast-undo:
    backgroundColor: "rgba(20, 20, 23, 0.58)"
    textColor: "{colors.lunar-silver}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    height: "48px"
    padding: "0 6px 0 20px"
---

# Design System: Lune

> **Canonical Source:** Maintained in `LuneServer/lune-brand` alongside [`BRAND.md`](BRAND.md), [`tokens.css`](tokens.css), and [`tokens.json`](tokens.json). Downstream clients (`lune/web`, `lune-apple`, `lune-android`) inherit this system and adapt it to each platform's native ergonomics (e.g. Liquid Glass on Apple platforms, DPAD focus halos on Android TV).

## Overview

**Creative North Star: "The Screen-Lit Room"**

Lune is a dark room lit by whatever is on the screen. The picture in front of you is the only source of colour; everything else is glass, silver type and shadow that takes its tint from the picture. Home proves the idea: the focused artwork is blurred far past recognition into an ambient wash behind the whole view, so the page turns amber, teal or violet with each flick of the shelf, and the floating glass rail lets that light through. Every viewer surface in the app inherits this: detail pages, libraries, My List, History, Collections, Watch Together, Requests, the theater player, sign-in, Settings, menus, sheets and modals all sit in the same room, and the Admin Console keeps the same materials at a denser operational setting.

The material is Apple-style dark glass, used with restraint. Chrome floats: a glass rail inset from the window edges on tablets and desktops, a glass tab pill floating above the home indicator on phones. Controls that sit on top of a picture are glass; content sitting on canvas uses opaque Graphite surfaces; featured artwork sits at large radii with soft deep shadows. The primary action is a white pill, one per context. Type is SF Pro (Inter where SF is unavailable, bundled locally) at bold display weights with tight tracking. Motion is a decelerating glide that makes a flick read as the card moving, never as text sliding.

This world rejects the category default: a static hero bolted over a stack of identical poster rows on one solid black canvas, a top navigation bar (tried and rejected), dashboard furniture (stats, counts, telemetry) on viewer surfaces, and colour added by the chrome.

**Key Characteristics:**
- Artwork carries the colour; the chrome is neutral silver and glass.
- Floating glass navigation: left rail from `md`, bottom tab pill below `md`.
- Ambient wash of the focused artwork behind picture-led views, veiled for contrast.
- Glass only for controls and chrome that float over pictures or video; opaque `bg-surface` on canvas.
- One white pill primary action per context; Details and secondary actions are glass.
- `28px` featured card radii, `16px` poster radii, deep soft shadows, receding neighbours.
- SF Pro / bundled Inter, bold, tight negative tracking at display sizes.
- Nothing appears twice on a page.
- Undo, not confirm, for reversible removals; reduced motion respected.

## Colors

A neutral obsidian-and-silver palette that deliberately has no brand hue, so the artwork supplies every colour on screen; the only saturated tokens are functional status signals.

### Primary
- **Pure White** (`#ffffff`): the primary pill's fill wherever it sits on artwork, in both themes. Also the app accent on dark canvas.
- **Pill Hover** (`#e5e5ea`): the white pill's hover fill.
- **Pill Ink** (`#0c0d12`): label, icon and resume-progress colour inside the white pill.

### Neutral
- **Obsidian Canvas** (`#09090b`): the dark canvas under everything, and under the ambient wash. Light theme swaps to `#f5f5f7`.
- **Graphite Surface** (`#141417`): the base mixed into glass (`42%` for control glass, `58%` for navigation glass) and the fill of opaque panels and sheets. Light theme: `#ffffff`.
- **Charcoal Elevated** (`#1e1e22`): the stage card's fill before artwork loads and behind the Lune placeholder mark. Light theme: `#e8e8ed`.
- **Lunar Silver** (`#f5f5f7`): primary text and active nav labels on dark. Copy on artwork is always this, whatever the app theme.
- **Silver Muted** (`#a1a1a6`): secondary text, inactive nav labels and icons, readable placeholders and deltas. Light theme: `#515154`.
- **Silver Subtle** (`#7c7c82`): muted captions, nav group labels, meta-line separators. Light theme: `#6e6e73`.
- **Daylight Ink** (`#1d1d1f`): light-theme primary text and accent, and the light-theme tone mixed into hairlines and fills.
- **Scrim Ink** (`#06070e`): the near-black, faintly blue base of the eased scrims laid over artwork under copy.

Hairlines, fills and focus rings are the adaptive tone (`#ffffff` on dark, `#1d1d1f` on light) at low alpha: `6%` hover fill, `8%` hairline, `12%` active fill and control glass inner highlight, `14%` glass border, `55%` focus ring (`--lune-border-focus`).

### Tertiary (functional only)
- **Lunar Blue** (`#64d2ff`; light `#0071e3`): telemetry and live status only — a library scanning, live Watch Together invites/sync, active transcode stream telemetry.
- **Healthy Green** (`#30d158`; light `#157a37`), **Warning Amber** (`#f5c451`; light `#945800`), **Danger Coral** (`#ff6961`; light `#d93025`): status, attention badges and destructive confirmation.

### Named Rules
**The Artwork Leads Rule.** The chrome never adds colour. On a viewer surface, every hue on screen comes from a picture or from a functional status token; if a decorative tint can be removed without losing meaning, remove it.

**The Live Blue Rule.** Lunar Blue means "something is happening on the server right now". It never decorates, never fills a primary action, and never appears in static viewer content.

## Typography

**Display Font:** SF Pro Display, falling back to the bundled Inter (variable 100 to 900), then Segoe UI and system-ui.  
**Body Font:** SF Pro Text with the same fallbacks; Inter's alternate glyphs (`cv02`, `cv03`, `cv04`, `cv11`) are on globally.  
**Mono:** `ui-monospace` / SF Mono, Admin Console only.

One family at every size, carried by weight and tracking rather than by a second face. Large type is bold and pulled tight; small type is regular or semibold at normal tracking. Inter is bundled and served from the same origin; no font is ever fetched from a third party.

### Hierarchy
- **Display** (`700`, `54px` at lg, `48px` at sm, `30px` on phones; line-height `1.02`; `-0.035em`): the title on the focused picture. Clamped to two lines, max `560px` measure.
- **Headline** (`700`, `32px`, `26px` on phones; line-height `1.25`; `-0.025em`): the page's own title, top left.
- **Title** (`600`, `18px`; `-0.02em`): row and section headings; a trailing chevron marks a heading that navigates.
- **Button** (`600`, `15px`): pill labels (`Play`, `Resume`, `Details`, `View series`).
- **Body** (`400`, `14px`; `1.43`): nav labels, menu items, meta lines (tabular figures), toast copy. The reason in a meta line (`Continue watching`, `2 new episodes`) is semibold primary; the rest is `80%` white on artwork or secondary on canvas, separated by a muted middle dot.
- **Label** (`600`, `11px`; `0.06em`, uppercase): group headers inside the rail, sheets and menus only (`Libraries`, `Discover`, `Console`). Phone tab labels use the same `11px` size at `500` (`600` when active), not uppercase.

### Named Rules
**The Tight Display Rule.** Anything `26px` or larger is bold with negative tracking between `-0.025em` and `-0.035em`; nothing under `18px` is tracked tighter than `-0.02em`.

## Layout

The app is a two-part frame: a floating navigation layer and a content column. From `md` (`768px`) the rail is a sticky full-height column inset `12px` from the window (`88px` wide icons-only at `md`, `256px` with labels from `lg` at `1024px`). Below `md`, navigation moves to a floating tab pill inset `16px` from the sides and `10px` above the safe-area inset, and content pads its bottom by `5.25rem` plus the inset so nothing hides under it. A slim, non-navigational phone header (`56px`) carries only the mark, notifications and the account avatar.

The content column centres at a `1600px` maximum with gutters of `16px` (phones), `24px` (`sm`) and `48px` (`lg`). Rows stack `40px` apart. Picture-led showpieces (the Home stage, title heroes) break out of the column and run under both window edges, fading out with a mask rather than being cut.

### Surface Archetypes
- **Home (The Shelf):** Centred `16:9` stage card at `min(900px, 64cqw)` (`76cqw` below `900px`; full width minus `64px` at `1.18` ratio on phones), neighbours at `60%` scale turned `18deg` away, looping order, page dots `20px` below, deduplicated discovery rows underneath.
- **Detail Pages (Hero + Tabs):** Full-bleed hero artwork under the glass rail (in Light Mode, a floating `28px`-radius card beside the rail), single action row, and content tabs below (`Episodes`, `Cast & crew`, `More like this`, `Chapters`, `Details`) with empty tabs hidden.
- **Libraries (Preview Beside the Wall):** On `xl+`, a viewport-locked frame keeps the header, filter chip row, and tall sticky preview panel anchored flush with the rail while a 5-column poster wall scrolls independently behind soft top/bottom alpha dissolve masks. Below `xl`, the poster wall runs full width and taps open the title directly.
- **Personal & Social Pages (My List, Collections, History, Watch Together, Requests):** Inherit the same typography, pills, and poster cards on flat canvas with opaque `bg-surface` panels (`24px` radius) and unified quiet rating chips (`4px` radius).
- **Theater Player:** Always dark-scoped (`data-theme="dark"`), cinema-first OSD and frosted glass drawers over video.
- **Admin Console:** Same neutral palette, typography, and opaque `bg-surface` panels tuned to a denser operational rhythm (`Operate` mode).

Breakpoints: `sm 640px`, `md 768px`, `lg 1024px`, `xl 1280px`; the stage uses container queries at `900px` and `640px`.

### Named Rules
**The Nothing Twice Rule.** A title appears once per page. Each row leaves out what the showpiece and every row above it already show, and an episode counts as its series. A row that empties out is hidden, not padded.

**The Floating Chrome Rule.** Navigation never spans the window edge to edge. It floats inset, with its own radius and shadow, so the picture passes behind and around it. No top navigation bar at any width.

## Elevation & Depth

Depth comes from three layers: the veiled ambient wash at the back, opaque pictures and panels in the middle with deep soft shadows, and glass chrome and controls in front. Shadows are long, low-opacity and pulled up (negative spread), suggesting a lit room rather than a drop shadow. Glass carries a `1px` inner top highlight so its edge catches light.

**Shadow Vocabulary**
- **Stage card** (`0 28px 60px -18px rgba(0, 0, 0, 0.55)`): featured pictures.
- **Poster card** (`0 14px 28px -16px rgba(0, 0, 0, 0.60)`): wall and row posters.
- **Control glass** (`inset 0 1px 0 tone/12%, 0 8px 24px -10px rgba(0, 0, 0, 0.35)`): glass buttons and arrows over artwork.
- **Navigation glass** (`inset 0 1px 0 tone/10%, 0 18px 40px -16px rgba(0, 0, 0, 0.50)`): the rail, the tab pill and floating toasts.

**Glass recipes.** Control glass: graphite surface at `42%`, `1px` `tone/14%` border, `blur(24px) saturate(1.7)`. Navigation glass: the same with the surface at `58%` so labels stay legible over any artwork.

**Ambient wash.** The focused artwork at `124%` size, `blur(80px) saturate(1.6)`, `85%` opacity (`60%` in light), fixed behind the view, under a veil running from `38%` to `80%` canvas (`55%` to `90%` in light). It cross-fades over `700ms` when focus moves, keeping the last loaded layer underneath so it never flashes to black.

### Named Rules
**The Glass Over Pictures Rule.** Glass exists only where a control or piece of chrome floats over a picture, video, or the ambient wash: the rail, the tab pill, toasts, arrows, Details, remove, player OSD. Content panels, cards and form fields on canvas are never glass.

**The Cinema Copy Rule.** Copy that sits on artwork is always cinema-light (the dark theme scoped onto it) over an eased scrim, in both app themes. In light mode, neighbour pictures stay at full brightness and `85%` opacity rather than dimming, because dimmed pictures read as milky on a light canvas.

## Shapes

Large and soft for pictures, fully round for actions, medium for list rows. Featured pictures take `28px` corners (`24px` on phones); the floating rail takes `26px` so it nests just inside the card language; bottom sheets, modals, and opaque canvas panels take `24px` corners; poster cards take `16px`; rows inside the rail, sheets and menus take `12px`; every action, chip-like toggle, page dot, tab, arrow and toast is a full pill (`9999px`). Small rating and technical spec badges are the `4px` exception. Borders are `1px` tone hairlines at `8%` to `14%`, never solid heavy lines.

## Components

### Buttons
Confident, round and few.
- **Primary (white pill):** pure white fill, pill ink label (`#0c0d12`) at `15px` semibold, `48px` tall (`44px` on phones), `20px` leading and `24px` trailing padding with an `18px` filled icon. Hover to `#e5e5ea`. Focus: `2px` focus ring offset `2px`. When resuming, a `3px` progress track sits inside the pill's lower edge in pill ink at `70%`. One per context.
- **Glass (secondary):** control glass, lunar silver label, same height and type as the primary; hover lifts the fill with `white/20%`. Used for Details and secondary actions over pictures.
- **Glass icon:** `44px` (`48px` at `sm`) round, glass, `18px` icon, an accessible name and title; carousel arrows sit centred on the card edges and scale `1.06` on hover; hidden on touch-only devices.

### Navigation
- **Rail (`md+`):** navigation glass at `26px` radius, sticky, inset `12px`. Mark and name, a search field (`12px` radius, `tone/6%` fill, shortcut hint), then:
  - **Top group:** `Home`, `My List`, `History`, `Watch Together`, `Collections` (Watch Together shows live invite badge when active; `History` remains separate from `My List`).
  - **Libraries:** ordered `Movies` → `TV Shows` → `Anime` (alphabetical within each kind). Icons: Movies = clapperboard, TV = television, Anime = flower (not sparkles), Collections = stacked cards. Active route draws with a heavier icon weight.
  - **Discover:** `Requests` (when enabled).
  - **Footer (above `tone/8%` hairline):** `Console` (admins), notifications, and account menu (which holds `Pair a device`, profile switching, theme, preferences, and sign out).
  - Items are `40px`, `12px` radius; inactive in silver muted with `tone/6%` hover, active in lunar silver semibold on `tone/12%`. At `md`, labels hide and status shows as a dot on the icon.
- **Tab pill (below `md`):** navigation glass, `64px`, four equal tabs (`Home`, `Libraries`, `Search`, `My List`), each a vertical icon-over-label stack; the active tab is a `tone/12%` pill inside the pill. `Libraries` opens an opaque bottom sheet with the same library ordering.
- **Bottom sheet / Modal:** opaque `bg-surface`, `24px` corners, `tone/12%` hairline, `50%` black backdrop, body scroll locked, Escape and backdrop close, `44px` close target.

### Rating & Spec Chips
IMDb, TMDB, Rotten Tomatoes, Metacritic, and technical badges (`4K`, `HDR`, `DUAL`) share one quiet tinted label system (`4px` radius, `tabular-nums` bold scores). Saturated colour stays strictly where it carries semantic meaning (fresh/rotten, Metacritic score bands).

### Feedback
- **Undo toast:** navigation glass pill, `48px`, centred above the tab pill on phones and `24px` from the bottom on desktop, `role="status"`. Copy names the thing (`Removed Title from Continue Watching`) and offers a `36px` `tone/12%` Undo pill. The removal applies at once and commits to the server after `5000ms` (or sooner on unmount/tab hide).

### Named Rules
**The One White Pill Rule.** A context has at most one white pill, and it is the thing the viewer most likely came to do (`Play`, `Resume`, `View series`). Everything else is glass or plain.

**The Undo, Not Confirm Rule.** A reversible removal happens immediately and offers Undo for five seconds; it never asks "Are you sure?". Confirmation dialogs are reserved for actions that cannot be reversed.

**The Still Room Rule.** Under `prefers-reduced-motion: reduce`, cards jump instead of gliding, the ambient wash swaps instead of cross-fading, copy appears without its settle animation, and spinners/pulses respect `motion-safe:`. Every new motion ships with its reduced-motion branch.

## Do's and Don'ts

### Do:
- **Do** let the focused picture tint the page through the ambient wash (`blur 80px`, `saturate 1.6`, veiled `38%` to `80%` canvas) on picture-led views.
- **Do** float navigation: the glass rail inset `12px` at `26px` radius from `md`, the `64px` glass tab pill below `md`.
- **Do** use control glass (`42%` surface, `blur 24px`, `saturate 1.7`, `tone/14%` border) only for controls over pictures, and navigation glass (`58%`) for chrome.
- **Do** make the primary action a white pill (`#ffffff`, label `#0c0d12`, hover `#e5e5ea`), one per context.
- **Do** give featured pictures `28px` corners (`24px` on phones) and the stage card shadow.
- **Do** set titles bold with tight tracking (`-0.025em` to `-0.035em`) in SF Pro / bundled Inter.
- **Do** scope the dark theme onto any copy that sits on artwork, over an eased Scrim Ink scrim.
- **Do** keep `44px` minimum interactive targets and WCAG AA (`≥ 4.5:1`) contrast on all readable text and placeholders.
- **Do** remove reversible things at once with a five-second Undo toast.
- **Do** give every glide (stage ease `cubic-bezier(0.22, 1, 0.36, 1)`) a reduced-motion branch.

### Don't:
- **Don't** add a top navigation bar at any width; the phone header carries only the mark, notifications and account.
- **Don't** leave a picture-led viewer page on flat canvas with a static hero over identical poster rows.
- **Don't** put glass on content panels, cards or form fields sitting on canvas.
- **Don't** use Lunar Blue, or any hue, decoratively; it marks live server activity only and never appears in static viewer content.
- **Don't** put stats, counts or server telemetry on viewer surfaces; they belong in the Console.
- **Don't** use uppercase tracked labels as kickers or eyebrows above headings; they are reserved for group headers inside the rail, sheets and menus.
- **Don't** merge History into My List; History is personal watch insights, My List is the future watch queue.
- **Don't** dim neighbour pictures in light mode; keep them at full brightness and `85%` opacity.
- **Don't** ask "Are you sure?" for something Undo can reverse.
- **Don't** load fonts or images from third parties; Inter is bundled and artwork comes from the server.
