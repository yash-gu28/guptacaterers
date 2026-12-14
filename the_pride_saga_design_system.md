---
name: "The Pride Saga — Jaipur Heritage Editorial"
description: "Editorial luxury design system rooted in Jaipur hospitality, pairing warm ivory and sand surfaces with deep royal maroon, antique gold, and refined serif typography."
---

## Overview

**The Pride Saga** by **Gupta Caterers and Event Management** embodies multi-generational Jaipur hospitality: warm, regal, trustworthy, and deeply personal. The visual language balances **editorial luxury** with approachable Rajasthani warmth—using sunlit ivory and sand neutrals as a calm canvas for rich celebration photography, deep royal maroon for primary authority, and antique gold for subtle architectural framing.

## Colors

The palette pairs **Royal Maroon** (`#400812` / `#5C1E26`) for primary actions and heritage anchoring with **Antique Gold** (`#7B5800` / `#D8A22E`) for ornamental accents and highlights, set against warm **Jaipur Ivory & Sand** surfaces (`#FDF9F2` to `#E6E2DB`) and deep espresso-charcoal ink (`#1C1C18`).

- **Primary & Primary Container:** Anchors primary CTAs, editorial callouts, and legacy feature bands.
- **Secondary & Gold Accent:** Reserved for fine architectural hairlines, heritage badges, and subtle interactive highlights.
- **Surface Tiers:** `surface` (`#FDF9F2`) steps gently through `surface-container-low` (`#F7F3EC`) and `surface-container` (`#F1EDE6`) to separate editorial chapters without heavy borders.

```yaml
colors:
  primary: "#400812"
  on-primary: "#FFFFFF"
  primary-container: "#5C1E26"
  on-primary-container: "#FFDADB"
  secondary: "#7B5800"
  on-secondary: "#FFFFFF"
  secondary-container: "#FFDEA6"
  on-secondary-container: "#271900"
  accent-gold: "#C59B38"
  tertiary: "#002416"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#003C27"
  on-tertiary-container: "#B7EFD0"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  background: "#FDF9F2"
  on-background: "#1C1C18"
  surface: "#FDF9F2"
  surface-dim: "#DDDAD3"
  surface-bright: "#FEFCF9"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F7F3EC"
  surface-container: "#F1EDE6"
  surface-container-high: "#EBE8E1"
  surface-container-highest: "#E6E2DB"
  on-surface: "#1C1C18"
  surface-variant: "#F5DDDD"
  on-surface-variant: "#534343"
  outline: "#867273"
  outline-variant: "#D8C1C1"
  inverse-surface: "#31302C"
  inverse-on-surface: "#F4F0E9"
  inverse-primary: "#FFB2B7"
```

## Typography

An editorial pairing of **Cormorant Garamond** for expressive, heritage-inspired display and section headings, **Imprima** for crisp, legible humanist sans-serif body copy and navigation, and **Source Code Pro** for structured tabular figures and dates. Every display or headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 50px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.2px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Cormorant Garamond"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Imprima"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Imprima"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "Imprima"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Imprima"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Imprima"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Imprima"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

The layout uses a **Fixed-Max-Width Grid** (`max-w-7xl` / `1280px` container) on desktop with a 12-column grid and `24px`–`32px` gutters, collapsing cleanly to a single-column fluid stack on mobile (`390px`) with `16px`–`24px` page margins. Built on an `8px` spacing base with a `4px` half-step.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-lowest`) and crisp `1px` `outline-variant` architectural borders rather than heavy drop shadows. Subtle ambient warmth (`shadow-sm` tinted with deep espresso) is reserved for elevated sticky navigation and interactive cards on hover.

## Shapes

Architectural restraint defines the shape language: crisp `4px` (`sm`) and `8px` (`DEFAULT`) corners on editorial cards, frames, and inputs, paired with `9999px` (`full`) pills for filter chips and secondary tags. Subtle double-rule or `outline-variant` inset frames evoke Jaipur haveli architraves without clutter.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is unhurried, graceful, and tactile. Interactive state changes resolve within `150ms`, while gallery filters, mobile drawers, and section reveals settle smoothly over `280ms` using deceleration curves. Only `transform`, `opacity`, and color properties animate, honoring `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, regal, grounded, and personal—reflecting a Jaipur family legacy where every guest is treated like family. Avoid corporate buzzwords ("synergy", "elevate", "seamless") in favor of concrete craft ("hand-pounded spices", "calm on-ground coordination", "haveli courtyards").
- **Capitalisation:** Title Case for major editorial headings and navigation links; Sentence case for body copy, descriptions, and testimonials.
- **Button and action labels:** Clear, hospitality-led verb phrases (*Plan Your Event in Jaipur*, *Book a Consultation*, *Explore Our Legacy & Work*, *Send Enquiry*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
