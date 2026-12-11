# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- Recruiters and hiring managers evaluating AKM Tanzir Ahmed for CS Engineer / ERP Analyst / Planner roles (inferred).
- Employers and clients checking shipped work, certificates, and contact routes before reaching out (inferred).
- The owner himself, who maintains and iterates on the site between applications and outreach (inferred).

## Product Purpose

A single-page personal portfolio that proves, with clickable evidence, the owner's professional record: factory ERP implementation, shipment-driven wash planning for global buyers, cloud/automation work, personal projects with live links, and verifiable certificates. Success means a visitor can verify the record quickly and reach out through the contact form, email, GitHub, or LinkedIn (inferred).

## Positioning

A dark terminal-style portfolio by a named, practicing engineer — not a generic template. The claim a neighbour could not truthfully copy is the linked evidence itself: live project demos, certificate verification links, and a CV-true work history (inferred).

## Operating Context

Desktop browsers (primary design surface, used at 100% zoom) and phones (responsive layout, hamburger navigation at small widths). Visitors typically arrive from GitHub, LinkedIn, or a shared resume link (inferred from OG/social meta in the markup). The owner iterates on the site from his own Windows workstation (inferred).

## Capabilities and Constraints

- Static single-file site (`index.html`) on GitHub Pages; no build step, no backend except the contact form relay and external outbound links.
- Hash-routed views: `#home`, `#about`, `#experience`, `#projects`, `#certificates`, `#contact`.
- All public facts must stay true to the owner's CV (authoritative CV PDF is kept outside the repo); never invent skills, certificates, dates, or metrics.
- Durable terminology constraints: branding is "CS Engineer | ERP Analyst | Planner"; the word "MIS" is never used; experience titles carry no rank prefixes.
- Performance constraint: one self-contained page; decorative layers (rain, stars, video cameo, Lottie) must never block or break core content, and must pause/degrade gracefully (saved-data, reduced-motion, tab-hidden).
- The hero clock is self-contained (pure HTML/CSS + JS) with no external dependency, so it can never break on a visitor's network.

## Brand Commitments

- Name: AKM Tanzir Ahmed; short logo form "TANZIR" with rainbow colour-cycle letters, acting as the Home link.
- Voice: direct, technical, terminal-flavoured (uppercase tracked section prompts, `$`-style labels, monospace everywhere).
- Assets: square portrait `assets/tanzir-square-v2.jpg` (uncropped framing), locked social card `assets/og.png`, certificate images under `assets/certificates/`, self-hosted aerospace media under `assets/aerospace/`.

## Evidence on Hand

- All public content lives in `index.html` (hero, stats, experience, education, 16 project cards with live/deploy links, 12 certificates with image + verify links, contact form).
- Standalone playable page: `dragon.html` + `dragon.js` (linked from the home quick-cards).
- `robots.txt` and `sitemap.xml` at the root; Open Graph / Twitter / JSON-LD structured data in the head.
- Absences to respect: there is no analytics, testimonial, pricing, or blog content in the repo — do not fabricate any.

## Product Principles

1. Evidence over claims — every project and certificate is one click from its live demo or verification page.
2. Legible first — ambient effects (rain, stars, fire, cameo video) never obscure names, numbers, or calls to action.
3. Fast and self-reliant — single static file, lazy decorative loads, everything core works offline of third-party services.
4. Honest on every screen — phone layout keeps the same facts and actions as desktop, with touch-sized targets.
5. Owner-controlled identity — dark terminal character is a feature, kept consistent across every surface added.

## Accessibility & Inclusion

- Skip-to-content link, visible `:focus-visible` outlines, sr-only text alternative for the visual clock, semantic landmarks/nav labels, and full `prefers-reduced-motion` support (animations, rain, video and Lottie are disabled or made static).
- Target standard is WCAG AA contrast for body text (inferred goal; not formally audited or certified — do not claim certification).
