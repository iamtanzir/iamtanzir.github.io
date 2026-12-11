---
name: AKM Tanzir Ahmed Portfolio
description: Dark terminal portfolio — matrix rain, galaxy warp stars, fire cursor, green-on-black monospace identity
colors:
  bg: "#000000"
  panel: "#0a0e17"
  panel-2: "#10151f"
  line: "#1c2433"
  primary: "#00ff88"
  primary-dim: "#0e3a26"
  text: "#e6edf3"
  muted: "#8b98a9"
  led-on: "#00ff41"
  led-dim: "#002b0d"
  led-bg: "#001a08"
  ember: "#ff7a1f"
  ember-glow: "rgba(255,110,20,0.85)"
  ember-deep: "rgba(255,60,0,0.45)"
  glow-warm: "rgba(255,105,35,0.13)"
  rainbow-red: "#ff4d4d"
  rainbow-blue: "#35a2ff"
  rainbow-gold: "#ffd700"
  rainbow-orange: "#ff8c1a"
typography:
  display:
    fontFamily: "'JetBrains Mono', 'Cascadia Code', Consolas, Menlo, monospace"
    fontSize: "clamp(1.6rem, 5.5vw, 2.6rem)"
    fontWeight: 700
    lineHeight: 1.15
  body:
    fontFamily: "'JetBrains Mono', 'Cascadia Code', Consolas, Menlo, monospace"
    fontSize: "clamp(14px, 0.3vw + 12px, 22px)"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "'JetBrains Mono', 'Cascadia Code', Consolas, Menlo, monospace"
    fontSize: "0.72rem"
    fontWeight: 700
    lineHeight: 1.4
  label-sm:
    fontFamily: "'JetBrains Mono', 'Cascadia Code', Consolas, Menlo, monospace"
    fontSize: "0.62rem"
    fontWeight: 700
    lineHeight: 1.4
rounded:
  sm: "4px"
  input: "6px"
  md: "8px"
  lg: "24px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  gutter: "clamp(16px, 3vw, 64px)"
  section-y: "clamp(18px, 3.5vh, 30px)"
components:
  button-primary:
    backgroundColor: "linear-gradient(180deg, rgba(255,255,255,0.10), rgba(255,255,255,0.03))"
    textColor: "{colors.primary}"
    borderColor: "rgba(0,255,136,0.3)"
    rounded: "{rounded.pill}"
    padding: "12px 26px"
  card:
    backgroundColor: "{colors.panel}"
    borderColor: "{colors.line}"
    rounded: "{rounded.md}"
  input:
    backgroundColor: "#05070c"
    textColor: "{colors.text}"
    borderColor: "{colors.line}"
    rounded: "{rounded.input}"
    padding: "11px 12px"
  nav-link:
    textColor: "{colors.primary}"
    borderColor: "{colors.primary-dim}"
    rounded: "{rounded.sm}"
    padding: "5px 13px"
---

# Design System

> Frontmatter above is normative. Prose below must never contradict it.
> Tokens extracted from `index.html` (the single-file site). Update this
> file whenever tokens or components change.

## Overview

Creative North Star: **"The Terminal Galaxy"**

A hacker-terminal portfolio floating in deep space: pure-black void,
monospace type everywhere, green-on-black structure, with a living
galaxy layer behind everything — matrix rain, Pantone-coloured warp
stars that stream slowly outward, an occasional dark orbit-video
cameo, and a fire cursor dot with ember particles. Effects are
ambience, never the message: content always sits legibly on top.

Aesthetic philosophy: terminal discipline (tracked uppercase labels,
hairline rules, `$`-prompt section heads) fused with deep-space
depth. Colour is used semantically — green means action/live/accent;
the TANZIR rainbow cycle is reserved for the logo, the avatar ring,
and the warp-star palette.

Visual anti-references (what this must NOT look like):
- Generic SaaS light templates or purple-to-blue gradient hero clichés
- Stock-photo portfolios with centred avatar-circle clichés
- Neon overload that buries text under effects, or animation at the
  expense of scroll/readability
- A cursor ring around the fire dot (owner-removed; dot only)

## Colors

- **Primary** `{colors.primary}` `#00ff88` — links, calls to action, focus
  outlines, active states, selection background.
- **Primary dim** `{colors.primary-dim}` `#0e3a26` — resting borders of
  links/logo chips; brightens to primary on hover/current.
- **Neutrals** — `{colors.bg}` `#000000` page void; `{colors.panel}`
  `#0a0e17` / `{colors.panel-2}` `#10151f` raised surfaces;
  `{colors.line}` `#1c2433` hairlines; `{colors.text}` `#e6edf3`
  body text on black (very high contrast); `{colors.muted}` `#8b98a9`
  secondary text only (labels, captions, footer).
- **Rainbow cycle accents** (logo letters, avatar conic ring, warp
  stars): `#00ff88`, `#ff4d4d`, `#35a2ff`, `#ffd700`, `#e6edf3`,
  `#ff8c1a` — plus the 16-colour Pantone-inspired warp palette
  (see starfield code: reds/oranges/yellows/greens/blues/violets/pinks/teals/white).
- **LED clock** `{colors.led-on}` `#00ff41` lit segments,
  `{colors.led-dim}` `#002b0d` unlit segments, `{colors.led-bg}`
  `#001a08` clock face.
- **Fire cursor** ember gradient `#fffbe0 → #ffd24a → {colors.ember}
  #ff7a1f → #ff2d00` with orange outer glow.
- Contrast rules: body text ≥ 4.5:1 on its background; muted text is
  never used for primary reading content.

## Typography

- One family everywhere: `JetBrains Mono` stack (Cascadia Code,
  Consolas, Menlo fallbacks). No serif/sans pairing — mono IS the voice.
- **Display** (h1): `clamp(1.6rem, 5.5vw, 2.6rem)`, line-height 1.15,
  letter-spacing 1px; the surname line uses an animated green sheen
  gradient clipped to text.
- **Body**: fluid root `clamp(14px, 0.3vw + 12px, 22px)`, line-height 1.6.
- **Labels**: uppercase, letter-spacing 1-2px, 0.62-0.8rem, green or
  muted depending on hierarchy (section prompts, stat labels, clock caption).

## Layout

- Single `.wrap` container: full width, no max-width cap, padded by
  `{spacing.gutter}`. Header is sticky (56px, blurred black).
- Hero: flex row — text column (`flex:1`) + square portrait right;
  stacks with portrait first on small screens, then single column.
- Hash-routed views (`#home #about #experience #projects
  #certificates #contact`): only one `.view.active` at a time;
  hero lives only on home; view changes land at top.
- Breakpoints: nav collapses to hamburger at ≤760px, tablet hero
  adjustments at ≤820px, small-phone tweaks at ≤480px.
- Section rhythm: `{spacing.section-y}` vertical padding, hairline
  separators, 8px-based spacing rhythm inside components.
- Anchor scrolling offset: `scroll-padding-top: 64px` (sticky header).
  No safe-area insets are applied (desktop-first site; revisit only
  if a native-webview shell is ever added — apply exactly once).

## Elevation & Depth

- Mostly flat: 1px `{colors.line}` borders and tonal panel fills do
  the separating; depth comes from glow, not drop shadows.
- Interactive glow: green `box-shadow` halos on hover/active
  (16-22px, low-alpha green), inset top highlight on glass buttons.
- Layer stack (back → front): starfield canvas + matrix rain (z 0/1)
  → vignette scrim → occasional orbit-video cameo (screen blend,
  z 1, hidden most of the time) → content (z 1) → sticky header
  (z 10) → fire canvas (z 90) → scanlines (z 100, pointer-events
  none) → cursor dot (z 10000).
- The avatar's spinning conic rainbow ring (plus a blurred, dimmed
  duplicate) is the one deliberate "effect" elevation.

## Shapes

- Radii: `{rounded.sm}` 4px nav chips/clock; `{rounded.input}` 6px
  inputs/hamburger/scrollbar thumb; `{rounded.md}` 8px cards/panels;
  `{rounded.lg}` 24px portrait (27px wrap); `{rounded.pill}` buttons
  and logo pill.
- Borders are hairline 1px everywhere; shapes stay rectilinear and
  terminal — circles only for dots (cursor, colon, dust, lights).

## Components

- **Header/nav**: sticky, `rgba(0,0,0,.85)` + 8px backdrop blur.
  Logo = TANZIR pill, each letter cycling rainbow colours (3.6s,
  staggered). Nav links are bordered chips; `aria-current="page"`
  gets filled green tint. Mobile: hamburger → dropdown panel.
- **Buttons** (`.btn`): pill, glass gradient fill, green border,
  radial green glow rising from the bottom on hover, sheen sweep;
  `.ghost` variant is quieter. Focus-visible: 2px green outline.
- **Cards** (project/cert/quick/skill/edu): panel fill, 1px line
  border, 8px radius; hover lifts border to green with soft glow.
  Pointer-tilt (desktop fine pointers only) adds a cursor-tracking
  radial glare, and deliberately settles flat over inner
  links/buttons so click targets never move.
- **Inputs** (contact form): `#05070c` fill, 11px×12px padding,
  6px radius, line border; native text cursor is kept inside text
  fields (custom dot hides there).
- **Clock**: seven-segment LED face built from pure HTML/CSS
  segments (no SVG markup, no network), green glow on lit segments,
  dim green unlit, dot-matrix texture overlay, AM/PM indicator,
  220px desktop / 180px phone, with an sr-only text twin that
  updates every second in Asia/Dhaka time.
- **Effects**: matrix rain (TANZIR palette, ~13fps throttle),
  galaxy warp starfield (dot / big dot / four-point sparkle stars,
  Pantone palette, very slow outward drift, above the scrim),
  occasional dark orbit-video cameo (plays once, others hidden
  during it), rare comet (~34s cycle), Lottie shuttle/rocket that
  appear only **after** a cameo ends, subtle cockpit frame with
  blinking corner lights, fire-ember cursor (dot only, no ring).
  All of it pauses/hides under `prefers-reduced-motion`, and heavy
  layers are throttled or paused when invisible/tabs hidden.
- **States**: every interactive element has hover, `:focus-visible`,
  active/current, and (where relevant) disabled styles; touch
  targets stay ≥40px in the mobile nav.

## Do's and Don'ts

- Do keep the dark terminal identity and green-accent discipline;
  verify every visual change at phone (~390px) and desktop widths.
- Do keep effects behind legible content; if text fights an effect,
  the effect loses.
- Do keep the clock fully self-contained (no external image/script/
  font dependency may ever gate it).
- Don't resurrect the cursor ring, frequent comets, or stick-like
  star streaks — owner rejected all three.
- Don't use purple-to-blue SaaS gradients, light backgrounds, or
  non-mono display fonts as the primary identity.
- Don't invent metrics, testimonials, or credentials (see PRODUCT.md).
- Don't ship a UI change without running the Impeccable detector
  and a rendered phone+desktop check (see craft-floor.md).
