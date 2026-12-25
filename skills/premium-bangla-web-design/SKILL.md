---
name: premium-bangla-web-design
description: Design premium, non-generic websites with Bangla typography — conjunct-safe type rules, Bangla/English font pairing, scroll motion that stays smooth on low-end Android, and anti-generic design checks. Use when building or reviewing a Bangla or bilingual marketing site, landing page or portfolio.
---

# Premium Bangla Web Design

## When to use

- A site's primary language is Bangla, or Bangla headlines sit beside
  English body/UI text.
- The audience mostly visits on low-end or mid-range Android phones.
- The design must feel premium and human, not like a template or an
  AI-generated landing page.

## Bangla typography rules (non-negotiable)

- **Never apply letter-spacing/tracking to Bangla text.** Tracking breaks
  conjuncts and matras and instantly looks broken to a Bangla reader.
  This includes "eyebrow" labels, buttons and uppercase-style treatments
  borrowed from Latin design systems.
- **Line-height at least 1.2 for headlines, more for body.** Bangla
  glyphs extend above and below the baseline; Latin-tight leading clips
  them. Mask/reveal animations need descender padding so text is not
  cut mid-animation.
- **Test conjunct-heavy words** (ক্ষ, স্ত্র, জ্ঞ, ঙ্গ) in every font and
  size you ship. A font that shapes simple words fine can still fail on
  conjuncts.
- **Self-host fonts** where possible and subset them; a heavy font
  payload is the first thing a slow connection punishes. Use
  `font-display: swap` and preload only the weights actually used.
- Pair deliberately: a display face for Bangla headlines, a readable
  Bangla text face, and a Latin face that matches in weight and mood.
  Defaulting everything to one generic Bangla font reads as unfinished.
  Check that numerals, punctuation and Latin words inside Bangla
  sentences sit comfortably in the chosen faces.

## Layout and visual system

- One accent colour, used with discipline, plus warm neutrals. Rainbow
  icon backgrounds, gradient text on every heading, and competing
  accent gradients are the fastest route to "AI-generic".
- Let the headline carry the design: large, confident Bangla type with
  one key word or line in the accent. Support it with real photography
  or product imagery, not stock illustration filler.
- Avoid decoration that does no work: floating chips, ping badges,
  aurora blobs, tilted marquees everywhere. One or two considered
  devices beat ten borrowed ones.
- Design the phone layout first at a real small width (360px), then
  expand. Most of the audience will never see the desktop version.

## Motion that survives low-end Android

- Animate `transform` and `opacity` only. Animating layout properties,
  large blurs and backdrop filters over big areas will stutter or drain
  battery on modest GPUs.
- Scroll-triggered storytelling (headings rising through a mask,
  staggered cards, sections that settle as they enter) reads as alive.
  Ambient-only motion — endless marquees, floating blobs, shimmer —
  reads as decoration over a static page. Prefer the former, measured.
- Keep simultaneous animations few; stagger with springs that finish,
  not loops that never rest. Respect `prefers-reduced-motion`.
- Budget the JavaScript. A heavy animation library plus a framework
  bundle can cost more than the design gains on a 3G connection. If a
  small amount of vanilla JS or CSS achieves the effect, ship that.
- Test on a real low-end device or throttled CPU/network profile, and
  scroll the whole page. "Smooth on my machine" is not evidence.

## Content and credibility

- Write headlines in the Bangla people actually speak, with English
  terms kept in English where that is how users say them (product names,
  model numbers, technical words). Translating everything into Bangla
  script makes copy harder, not more local.
- No invented statistics, user counts or testimonials. If a number is
  aspirational, it does not belong on the page as fact.
- One clear action per section. A visitor on a phone should never have
  to guess what to tap next; keep tap targets large and contact options
  (call, WhatsApp, form) reachable without hunting.

## Review pass before delivery

- Screenshot the page at phone width: hero, mid-scroll, and any overlay
  or menu state. Look at your own screenshots critically before showing
  anyone — clipped Bangla glyphs, cut-off faces in photos, and
  animations that vanish are usually visible there first.
- Read every Bangla line aloud. If it sounds like translated English,
  rewrite it.
- Check contrast of accent-on-dark and text-on-image at small sizes.
- Verify the page with fonts blocked/slow: layout should not collapse
  or jump violently when Bangla fonts arrive.

## Guardrails

- No letter-spacing on Bangla, anywhere, including inherited utility
  classes from a Latin design system.
- No fake metrics, fake reviews, or borrowed brand assets.
- Do not ship motion you have not scrolled through on a throttled
  profile or real device.
- Do not let a CMS or template default override the typography rules;
  check the rendered page, not just the source.

## Output checklist

- [ ] Bangla type: no tracking, headline line-height ≥ 1.2, conjuncts
      tested, fonts self-hosted/subset with swap.
- [ ] One accent + warm neutrals; headline-led layout; no decorative
      clutter devices.
- [ ] Phone-first layout verified at ~360px with real screenshots,
      including mid-scroll and overlay states.
- [ ] Motion uses transform/opacity, is scroll-triggered and finite,
      respects reduced-motion, and is smooth under throttling.
- [ ] Copy in natural spoken Bangla with English terms kept in English;
      no invented stats.
- [ ] One clear action per section; large tap targets; contact path
      obvious on mobile.
