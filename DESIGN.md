---
name: Artisanal Hearth
colors:
  surface: '#fdf9f3'
  surface-dim: '#dddad4'
  surface-bright: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e6e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#4d444b'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0ea'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fdf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e6e2dc'
  fig-deep: '#4A2C4D'
  amber-glow: '#D9A441'
  parchment: '#FAF6F0'
  ink: '#221E1F'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  price-tag:
    fontFamily: Literata
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1100px
  gutter: 24px
  margin-mobile: 20px
  section-gap: 80px
---

## Brand & Style

The design system for this brand is built on a "Sophisticated Local" aesthetic. It balances the grounded, tactile nature of a neighborhood roastery with the refined precision of modern hospitality. The visual direction is **Minimalist with Tactile accents**, emphasizing high-quality typography and a restricted color palette to reflect the "Roasted here. Baked here." philosophy.

The emotional response should be one of quiet confidence and warmth. It avoids the clutter of typical "fast-casual" dining interfaces, instead opting for a spacious, editorial feel that treats a coffee menu with the same respect as a gallery guide. The dry-humored, plainspoken voice is supported by a layout that is direct, unpretentious, and extremely efficient.

## Colors

The palette is driven by natural, organic tones. 
- **Parchment (#FAF6F0)** serves as the expansive canvas, providing a warmer, more inviting atmosphere than pure white. 
- **Fig Deep (#4A2C4D)** is used for primary actions, structural elements, and high-impact headings, providing a sophisticated depth that replaces standard blacks or blues.
- **Amber Glow (#D9A441)** is strictly reserved for small-scale accents: icons, price tags, or subtle "open" status indicators. It must never be used for long-form text to ensure legibility and brand restraint.
- **Ink (#221E1F)** provides the necessary contrast for body copy, ensuring the "plainspoken" voice is easily legible.

## Typography

The typography pairings contrast the intellectual weight of a serif with the utilitarian clarity of a modern grotesque.

- **Headlines:** Uses **Literata**. This choice brings "character" through its slightly irregular, bookish details, reinforcing the "About" page's story-driven focus. Large headlines should use tighter letter-spacing for a more impactful, editorial appearance.
- **Body:** Uses **Hanken Grotesk**. It is clean, exceptionally legible on mobile screens, and provides a neutral "plainspoken" backdrop for the more expressive headlines.
- **Functional Text:** Prices and dietary markers (V, VG, GF) utilize italicized Literata or bold Hanken Grotesk to create a clear visual hierarchy within the menu sections.

## Layout & Spacing

This design system employs a **Single-Column Optimized Fluid Grid**. While it scales to a 12-column structure on desktop for the Menu and Catering packages, the core design philosophy is "Mobile-First/Stack-First."

- **Mobile:** A single column with 20px side margins. Elements like catering packages and menu categories stack vertically to ensure zero cognitive load.
- **Desktop:** A maximum container width of 1100px ensures line lengths for the founding story remain readable. 
- **Vertical Rhythm:** Generous white space (Section Gaps of 80px+) is used to separate the "Job" of each page section, allowing the photography and typography to breathe.
- **The "First Screen" Rule:** On the Home and Visit pages, critical info (Hours/Address) is pinned or prioritized to ensure it appears above the fold (approx. 600px height) without scrolling.

## Elevation & Depth

This design system avoids heavy shadows and skeuomorphism, opting for **Tonal Layers** and **Low-Contrast Outlines**.

- **Surfaces:** Most content sits directly on the "Parchment" background. Depth is created by using "Fig Deep" as a solid background color for primary CTA sections or the site footer.
- **Outlines:** Menu sections and catering cards use 1px solid borders in a slightly darker shade of the background color (or 10% opacity Ink) to define boundaries without adding visual weight.
- **Photography:** Images should be the primary source of depth. Use full-width "hero" placements or contained cards with sharp edges to create a sense of physical space.

## Shapes

The shape language is **Soft (0.25rem)**. 

- **Elements:** Buttons and input fields use a subtle 4px radius. This is enough to feel "warm" and "approachable" without becoming "bubbly" or "childish," maintaining the "dry-humored" professional tone.
- **Photography:** Photos should remain sharp-cornered (0px radius) to maintain an editorial, high-end look that contrasts with the soft corners of the UI components.
- **CTAs:** Primary buttons use the Soft radius to feel clickable and friendly.

## Components

- **Primary Button:** Solid "Fig Deep" background with "Parchment" text. 4px rounded corners. Center-aligned for mobile. This is used for "Find us" and "Order catering."
- **Secondary Link:** Underlined text in "Ink" or "Fig Deep." No background. Used for the "Menu" link on the Home page.
- **Menu Card:** A simple vertical list. Item name (Body-LG Bold) and Price (Price-tag) sit on the same line, with a dotted leader or simple spacing. Dietary markers sit to the right in "Amber Glow" labels.
- **Catering Package:** A contained box with a 1px border. The price is prominent at the top in "Fig Deep." On mobile, these stack; on desktop, they sit three-across.
- **Navigation:** A minimal text-only bar at the top. On mobile, a simple "Menu" trigger or a horizontal scroll of links is preferred over a complex hamburger menu to stay "plainspoken."
- **Status Indicator:** A small "Amber Glow" dot next to opening hours to indicate if the café is currently "Open."
- **Footer:** Full-width "Ink" or "Fig Deep" background with "Parchment" text. High contrast to signal the end of the page content.