---
name: Artisan Industrial
colors:
  surface: '#fdf8f8'
  surface-dim: '#ddd9d8'
  surface-bright: '#fdf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f2'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#161717'
  on-primary: '#ffffff'
  primary-container: '#2b2b2b'
  on-primary-container: '#939292'
  inverse-primary: '#c8c6c5'
  secondary: '#bb0016'
  on-secondary: '#ffffff'
  secondary-container: '#e42027'
  on-secondary-container: '#fffbff'
  tertiary: '#241300'
  on-tertiary: '#ffffff'
  tertiary-container: '#402502'
  on-tertiary-container: '#b38b5e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ac'
  on-secondary-fixed: '#410003'
  on-secondary-fixed-variant: '#93000f'
  tertiary-fixed: '#ffddba'
  tertiary-fixed-dim: '#ecbe8e'
  on-tertiary-fixed: '#2b1700'
  on-tertiary-fixed-variant: '#5f401a'
  background: '#fdf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
  charcoal-dark: '#1A1A1A'
  timber-oak: '#A67C52'
  ash-gray: '#F5F5F5'
  warning-red: '#B2171D'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style

The design system for RW Joinery and Woodworks embodies the precision of modern engineering fused with the soul of traditional craftsmanship. The brand personality is authoritative, durable, and sophisticated, reflecting high-end South African joinery.

The visual style is **Corporate / Modern** with a structural, architectural edge. It prioritizes clarity and high-quality imagery of wood grains and finished projects. By combining industrial charcoal tones with vibrant red accents, the UI creates a high-contrast environment that feels both premium and hardworking. The emotional response should be one of absolute trust and "measured-twice, cut-once" reliability.

## Colors

The color palette is derived directly from the brand’s visual identity and the materials of the trade. 

- **Primary (Deep Charcoal):** Used for primary text, navigation backgrounds, and structural elements to provide a weighted, grounded feel.
- **Secondary (Vibrant Red):** Used sparingly for call-to-action buttons, key highlights, and active states to draw the eye with precision.
- **Tertiary (Warm Wood):** A set of wood-inspired ochre and sienna tones used for accents, dividers, or subtle background washes to soften the industrial palette.
- **Neutral:** Pure white and soft grays provide the "canvas" for the woodworking projects to stand out.

The default mode is **Light**, utilizing large amounts of white space to mirror a clean, professional workshop.

## Typography

This design system uses a technical pairings of fonts to balance modernity and tradition.

- **Headlines:** Uses **Hanken Grotesk**. Its sharp, geometric terminals and high legibility evoke architectural blueprints and modern precision.
- **Body Text:** Uses **Source Serif 4**. This provides a literary, established feel that speaks to the history and heritage of the woodworking craft. It ensures long-form project descriptions remain comfortable to read.
- **Labels and Data:** Small caps and increased letter spacing in Hanken Grotesk should be used for technical specifications (e.g., wood type, dimensions) to maintain a functional, catalog-like appearance.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** on desktop to maintain a controlled, gallery-like feel, transitioning to a fluid model on mobile.

- **Grid:** A 12-column grid is used for desktop. Components should align to the grid to mirror the "joinery" concept—where every piece has a designated place.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **Density:** The design system favors "Wide" density. Generous margins around high-resolution photography are essential to convey a sense of luxury and allow the craftsmanship to breathe.

## Elevation & Depth

To maintain a "physical" feel without being dated, the design system utilizes **Tonal Layers** and **Low-contrast outlines**.

- **Surfaces:** Depth is created through subtle shifts in background color (e.g., moving from White to Ash Gray) rather than heavy shadows.
- **Borders:** 1px solid borders in Charcoal (at 10-15% opacity) are used to define zones, mimicking the clean lines of a technical drawing.
- **Shadows:** When necessary for interactivity (like hovering over a project card), use a single, high-diffusion "Ambient" shadow: `0 4px 20px rgba(0,0,0,0.08)`. This keeps the UI feeling light yet grounded.

## Shapes

The shape language is **Soft (0.25rem)**. 

While the brand is modern, overly rounded or pill-shaped elements conflict with the straight edges and precision of joinery. The subtle 4px radius on buttons and containers softens the "industrial" edge just enough to feel approachable and premium, without losing the architectural strength of a square corner. 
- **Buttons:** Use the standard 4px radius.
- **Cards:** Use the standard 4px radius.
- **Media/Photos:** Keep corners sharp (0px) to emphasize the cuts of the wood.

## Components

- **Buttons:** Primary buttons use the Vibrant Red background with White Hanken Grotesk text in semi-bold. Secondary buttons use a Deep Charcoal outline with no fill.
- **Cards:** Project cards should feature full-bleed imagery with a text overlay or a simple Ash Gray footer. The focus is always the wood grain.
- **Input Fields:** Use a 1px Charcoal outline that thickens to 2px on focus. Labels should be Hanken Grotesk (Label-md) placed above the field.
- **Chips/Tags:** Used for categorizing wood species (e.g., "Oak", "Teak"). These should have a Warm Wood (Tertiary) background with dark text to differentiate from functional UI elements.
- **Dividers:** Use thin, horizontal rules that mimic the "hairline" precision of a marking gauge.
- **Featured Quote:** A special component for testimonials using Source Serif 4 in italic, set against a subtle wood-textured background or a Timber-Oak tinted wash.