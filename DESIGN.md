---
name: Gram Academic Underground
colors:
  surface: '#121317'
  surface-dim: '#121317'
  surface-bright: '#38393d'
  surface-container-lowest: '#0d0e12'
  surface-container-low: '#1a1b1f'
  surface-container: '#1e1f23'
  surface-container-high: '#292a2e'
  surface-container-highest: '#343539'
  on-surface: '#e3e2e7'
  on-surface-variant: '#bec8d1'
  inverse-surface: '#e3e2e7'
  inverse-on-surface: '#2f3034'
  outline: '#88929b'
  outline-variant: '#3e4850'
  surface-tint: '#86cfff'
  primary: '#86cfff'
  on-primary: '#00344c'
  primary-container: '#24a1de'
  on-primary-container: '#00344c'
  inverse-primary: '#00658f'
  secondary: '#c9c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#999797'
  on-tertiary-container: '#303030'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c8e6ff'
  primary-fixed-dim: '#86cfff'
  on-primary-fixed: '#001e2e'
  on-primary-fixed-variant: '#004c6d'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#121317'
  on-background: '#e3e2e7'
  surface-variant: '#343539'
typography:
  display-xl:
    fontFamily: Playfair Display
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: -0.02em
  display-xl-mobile:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 38px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  data-mono:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-caps:
    fontFamily: Space Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  unit: 4px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style

This design system embodies the intersection of elite academia and digital rebellion. It is crafted for an audience that values exclusivity, technical literacy, and the "cult" nature of the Telegram movement. The aesthetic avoids the playful chaos of typical meme coins in favor of a **Cinematic Minimalism**—a style that feels like a high-end editorial publication for an underground society.

The emotional response should be one of "sophisticated defiance." By utilizing expansive whitespace, precision-engineered typography, and a "dark-room" atmosphere, the UI establishes $PG as a serious intellectual force within the decentralized space. The visual narrative focuses on freedom and mystery, using sharp edges and high-fidelity imagery to differentiate from the rounded, soft aesthetics of mainstream SaaS.

## Colors

The palette is anchored in a **Deep Cinematic Dark** scheme. The primary background is nearly black, creating a high-contrast stage for technical data and editorial headlines. 

- **Primary (#24A1DE):** Known as "Telegram Blue," this is the sole spark of color. It is used exclusively for critical calls to action, active states, and tactical highlights.
- **Secondary/Surface (#0D0D0D, #1A1A1A):** These deep grays define the hierarchy of containers without breaking the dark-room immersion.
- **Neutral (#8E8E93):** A muted slate used for secondary labels and metadata to ensure the primary white text remains the focal point.
- **Accents:** Use pure White (#FFFFFF) for primary text to ensure maximum readability against the dark void.

## Typography

The typography strategy is a "Dual-World" approach.

1.  **The Authority (Serif):** *Playfair Display* is used for large headlines. Its high contrast and elegant serifs evoke the "Professor" persona—authoritative, academic, and timeless.
2.  **The Engine (Sans/Mono):** *Geist* provides a clean, technical body font for readability. *Space Mono* is reserved for labels, data, and "Telegram-vibe" snippets, reinforcing the developer-centric, underground nature of the project.

All headlines should favor tight tracking and significant vertical margins to maintain the editorial feel.

## Layout & Spacing

This design system utilizes a **Fixed Grid** on desktop to maintain the precision of an editorial layout. 

- **Grid:** A 12-column grid with generous 24px gutters.
- **Whitespace:** Elements are given excessive "breathing room" to signify luxury. Section gaps of 120px+ are encouraged to separate distinct thoughts and movements.
- **Mobile:** Transition to a 4-column fluid grid. Margins compress to 20px, but vertical spacing remains high to prevent the "cluttered crypto" look.
- **Alignment:** Content should predominantly be left-aligned to mirror classic manuscript layouts, with specific data-heavy modules using monospaced grids.

## Elevation & Depth

To maintain the "Underground" aesthetic, traditional drop shadows are strictly prohibited. Depth is achieved through **Tonal Layering** and **Low-Contrast Outlines**.

- **Surface Tiers:** Use subtle variations of near-black (#0D0D0D vs #141414) to differentiate cards from the background.
- **Borders:** Instead of shadows, use 1px solid borders in #242424 for containers.
- **Atmosphere:** Deep background blurs (32px+) are used only on fixed navigation bars or overlays to maintain a sense of translucent glass without the "frosted" white look—keep it dark and obsidian-like.

## Shapes

The shape language is **Sharp (0px)**. 

To evoke a sense of architectural precision and technical rigor, all buttons, cards, and input fields use 90-degree corners. This "brutalist luxury" approach rejects the soft, friendly roundness of consumer apps, signaling that the design system is built for a sophisticated, focused user base.

## Components

- **Buttons:** Primary buttons are sharp-edged blocks of Telegram Blue with black text. Secondary buttons are transparent with 1px white or blue borders. 
- **Cards:** High-fidelity containers with 1px #242424 borders. No padding on imagery—images should bleed to the edge of the card to mimic magazine spreads.
- **Inputs:** Minimalist bottom-border only, using Space Mono for placeholder text. The cursor should be a solid block, mimicking a terminal interface.
- **Data Tables:** Pure technical layouts using Space Mono. Rows are separated by thin 1px lines. No alternate row coloring; use hover-state highlights in very subtle gray.
- **The "Intel" Feed:** A specialized list component that mimics Telegram messages but with refined typography and no "bubbles." Just raw text, timestamps, and sharp-edged media attachments.