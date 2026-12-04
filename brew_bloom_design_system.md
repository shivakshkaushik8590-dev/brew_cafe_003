---
name: "Brew & Bloom — Botanical 3D Café Design System"
description: "Editorial botanical café design system pairing warm cream surfaces, deep forest green accents, and tactile 3D depth with Crimson Pro serif display and Commissioner sans-serif."
---

## Overview

Brew & Bloom is a contemporary specialty café that blends artisanal coffee craft, fresh botanical aesthetics, and serene architectural warmth. The interface feels like a tactile, sunlit editorial magazine brought into three dimensions: generous warm cream negative space, oversized serif typography, soft layered surfaces, and subtle parallax depth that frames realistic 3D product renders and architectural photography without clutter.

The design style pairs **Warm Minimalism** with **Tactile Editorial Depth**. Surfaces step outward through warm cream, soft beige, and deep forest green rather than relying on heavy borders or harsh drop shadows. Every interaction feels unhurried, welcoming, and intentional.

## Colors

The palette preserves Brew & Bloom's five signature brand colors verbatim while organizing functional text and container roles for guaranteed WCAG AA contrast.

- **Warm Cream (`#F5EFE5`):** Primary canvas and breathing room across all sections.
- **Deep Forest Green (`#183D32`):** Primary brand anchor for hero headlines, primary CTAs, and high-contrast editorial bands.
- **Coffee Brown (`#795548`):** Secondary warmth for roasted accents, price tags, and subtle espresso-toned highlights.
- **Muted Sage (`#A8B5A0`):** Botanical accent for soft tags, subtle dividers, and nature-inspired badges.
- **Soft Beige (`#DCCBB5`):** Elevated surface container for menu cards, editorial callouts, and warm image frames.

```yaml
colors:
  warm-cream: "#F5EFE5"
  deep-forest-green: "#183D32"
  coffee-brown: "#795548"
  muted-sage: "#A8B5A0"
  soft-beige: "#DCCBB5"
  primary: "#183D32"
  on-primary: "#FFFFFF"
  primary-container: "#C3EBDB"
  on-primary-container: "#002118"
  secondary: "#795548"
  on-secondary: "#FFFFFF"
  secondary-container: "#FFDBCF"
  on-secondary-container: "#2E150B"
  tertiary: "#A8B5A0"
  on-tertiary: "#141E10"
  tertiary-container: "#D9E7D0"
  on-tertiary-container: "#141E10"
  surface: "#F5EFE5"
  surface-container-lowest: "#FFFBFF"
  surface-container-low: "#F6F0E6"
  surface-container: "#E8E2D8"
  surface-container-high: "#DCCBB5"
  on-surface: "#1D1B16"
  on-surface-variant: "#49473F"
  outline: "#7A776F"
  outline-variant: "#CBC6BC"
```

## Typography

Brew & Bloom pairs **Crimson Pro**—an Old Style Garalde serif with expressive editorial curves and graceful italics—for display and section headlines, with **Commissioner**—a clean, open-aperture humanist sans-serif—for navigation, buttons, and body descriptions. **Source Code Pro** handles tabular pricing, opening hours, and location coordinates.

```yaml
typography:
  display-xl:
    fontFamily: "Crimson Pro"
    fontSize: 72px
    fontWeight: 600
    lineHeight: 76px
    letterSpacing: -1.5px
  display-xl-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Crimson Pro"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Crimson Pro"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Crimson Pro"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Crimson Pro"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The website uses a **12-column Fluid-to-Fixed Editorial Grid** capped at `1280px` on desktop with generous outer margins and asymmetric two-column splits for storytelling sections. An `8px` base rhythm (with `4px` micro-steps) keeps card padding, grid gutters, and section breathing room aligned.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 64px
  section-lg: 96px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Soft Ambient Shadows** tinted in warm espresso and deep forest tones—never harsh pure-black shadows or heavy 1px borders. Interactive 3D product cards lift smoothly on hover (`translateY(-6px)` with subtle 3D perspective tilt), while overlapping architectural photography uses layered z-index framing over warm cream and soft beige surfaces.

## Shapes

Organic, welcoming curvature softens every rectangular container. Pill buttons invite touch, while editorial photography and 3D product cards use generous rounded corners that step down proportionally when nested.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is unhurried, botanical, and physically grounded—never frantic or distracting. Subtle ambient floating for hero petals and coffee beans uses slow, organic easing, while hover elevations on 3D product cards respond crisply. All animations respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
  card-lift:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  ambient-float:
    duration: 6000ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of voice:** Warm, poetic, unhurried, and sensory. Copy celebrates craft, aroma, natural light, and quiet connection—avoiding generic food-delivery urgency or tech buzzwords.
- **Capitalisation:** Title Case for primary display headings and navigation links; Sentence case for supporting descriptions and microcopy.
- **Button and action labels:** Action-oriented, inviting phrases (`Explore Our Menu`, `Discover Our Café`, `Get Directions`).
- **Numbers and pricing:** Prices use clean currency formatting with `tabular-nums` (`$5.50`, `$6.25`) and opening hours use consistent 12-hour ranges (`7:30 AM – 7:00 PM`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
