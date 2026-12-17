# Product

<!-- impeccable:product-schema 1 -->

> **Canonical Source:** Maintained in `LuneServer/lune-brand` alongside [`DESIGN.md`](DESIGN.md) and [`BRAND.md`](BRAND.md). Client repos keep no copies; this is the product context for every Lune client.

## Platform

web, tvOS, iOS, iPadOS, Android TV, Android

Lune is one server with several clients sharing the same API:

- **Web client and Admin Console**, bundled with the server in `LuneServer/lune` and served from the same origin.
- **Apple clients** in `LuneServer/lune-apple`: tvOS 26+ first, plus iPhone and iPad.
- **Android clients** in `LuneServer/lune-android`: Android TV first, plus phones.

Where the web client and the Apple TV app share an element, the web version follows the Apple TV shape.

## Users

**Primary: household viewers.** Non-technical family and friends who open Lune to find something and press play, on a TV, a phone, a tablet or a desktop browser. They don't know or care what a transcode, a library scan or a reverse proxy is. Many watch remotely, from another house. Design decisions favour them first.

**Secondary: the server owner (admin).** A self-hoster running Lune in one container on a home server, NAS or Unraid box. They install it, add libraries, invite people, approve Requests, and watch health, live streams and Insights in the Console. The Console can be denser and more technical than the viewer surfaces, but it must not feel like an afterthought.

Profiles inside one account (up to 10, optional PINs, Kids profiles with age-rating limits) mean one person's screen may be used by several people, including children.

## Product Purpose

Lune is a fast, self-hosted media server for movies, TV shows and anime, with a bundled web client and native apps. It exists so a household can have a Plex-quality viewing experience on media they own, with no cloud account and nothing else to set up.

Success means: family members reach their show and start watching without help; playback just works (Direct Play when possible, GPU transcoding when not); and the owner can expose it to the internet without worrying about it.

Lune is in early development and moves quickly; it may be unstable between releases.

## Positioning

All four of these are core claims, together:

1. **Plex polish, self-hosted.** Apple TV-level polish and smoothness, with no cloud account, fully self-hosted.
2. **One container, zero setup.** No separate database, cache or reverse proxy. Automatic HTTPS. Point it at folders and watch.
3. **Secure by default.** Safe to put in front of family over the internet: signed stream URLs, 2FA, rate limiting and bans, a native CrowdSec bouncer, and a small audited gate for remote access. "As smooth as Plex, but safe."
4. **Anime done properly.** Anime series and films share a library with everything else, absolute episode numbers land in the right season, and Subbed or Dubbed is remembered per show.

## Operating Context

- **Viewers:** browse Home (Continue Watching, Next Up, Recently Added), libraries, collections, search, My List, and detail pages; then the theater player (subtitles, audio tracks, quality, skip intro/recap/credits, trickplay, Up Next). Watch Together rooms with a lobby where everyone readies up. Requests for things not in the library. Per-user watch history.
- **Admins:** the Console in the web client (server health, live streams, alerts, libraries and scans, users and invites, metadata and image editors, notifications, backups, edge security), Insights, and Requests approval with Radarr/Sonarr hand-off.
- **Environments:** TVs driven by a remote (Apple TV, Android TV), phones and tablets (native apps, or the web client with a bottom tab bar below `md`), and desktop browsers, all against the same API. Media is often watched in a dark room; the player is always cinema-dark.
- **Remote access:** family are non-technical and won't install a VPN or Tailscale. Smart TVs (Samsung, LG) need a public endpoint. Recovery and onboarding happen through invite links, access links or pairing codes shared out of band; an unapproved visitor sees nothing that reveals the server exists.
- **Bringing history:** owners migrating from Plex, Jellyfin or Emby can import watch state.

## Capabilities and Constraints

- The server is a single `CGO_ENABLED=0` container; the web client is a static SPA with no Node.js runtime in production.
- The web client runs under a strict CSP (`script-src 'self'`) with same-origin CSRF checks. No client makes third-party runtime calls: Inter is bundled, Google Fonts is never called, and artwork comes from the server.
- Media URLs are short-lived signed URLs; cookies and tokens never appear in them.
- Library ACLs and `max_content_rating` apply to every catalog, search, artwork and playback query, so any surface on any client may show a filtered view of the catalog.
- Themes: Dark, Light and Auto for the app; the video player is always dark.
- Watch Together is same-server only (accounts and profiles on this Lune), with invites by username, favourites and invite links. No guest passes, no federation.
- Terminology in use: Library, Collection, My List, Continue Watching, Next Up, Recently Added, Watch Together, Requests, Insights, Console, Profile, Kids profile, Direct Play, Subbed/Dubbed, Versions/Editions. Every client uses the same terms.

## Brand Commitments

- **Name and tagline:** Lune — *Your universe. Your media.*
- **Mark:** the Horizon mark (moon rising over a widescreen horizon with three reflection bars) and its lockups, from [`svg/`](svg/) and [`png/`](png/). The mark is fixed.
- **Fixed principles:** artwork carries the colour, and the chrome stays out of its way; colour accents are restrained and functional (status, live playback, telemetry), not decorative.
- **Open:** exact tokens in [`tokens.css`](tokens.css) and [`tokens.json`](tokens.json) (hexes, including the `#09090B` canvas), fonts and type scale can change through design work. This repo stays the place where those decisions are recorded and synced from.
- **Voice (from the README and UI copy):** plain, short, confident sentences; concrete features over adjectives; British spelling ("colour", "favourite").

## Evidence on Hand

- Screenshots of the shipped web client (home, detail, player, together, console, insights), kept in the `lune` repo's docs.
- Brand assets in this repo: [`BRAND.md`](BRAND.md), SVG/PNG marks, [`tokens.css`](tokens.css), [`tokens.json`](tokens.json).
- Profile avatars: 10 illustrated celestial icons, shipped with the web client.
- TMDB attribution logo: official, unmodified.
- Feature and configuration facts: the `lune` repo's README.
- **Absent, do not fabricate:** user counts, testimonials, reviews, press, benchmarks, performance numbers, pricing.

## Product Principles

1. **Family first, owner second.** If a viewer would need to ask the admin for help, the design isn't done.
2. **It should just play.** Hide the machinery (codecs, transcodes, scans) from viewers; surface it clearly to the owner in the Console.
3. **Safe without friction.** Security is a feature people shouldn't notice: no extra steps for family, and nothing exposed that doesn't need to be.
4. **One thing, done properly.** Prefer depth on real household jobs (resume, next episode, subtitles, sub/dub, watching together) over breadth.
5. **Same product everywhere.** Web, Apple and Android should feel like one product sharing the same API, terms and behaviours.

## Accessibility & Inclusion

- Kids profiles and age-rating limits are enforced everywhere; surfaces must work for children using a parent's screen.
- [`BRAND.md`](BRAND.md) documents contrast for its palette with text roles at WCAG AA or better; keep at least AA for text.
- Subtitle appearance (size, colour, background, timing) is user-configurable and synced across devices.
