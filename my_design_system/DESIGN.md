---
name: My Design System
colors:
  surface: '#fff8f2'
  surface-dim: '#e0d9d0'
  surface-bright: '#fff8f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#faf2ea'
  surface-container: '#f4ede4'
  surface-container-high: '#eee7de'
  surface-container-highest: '#e9e1d9'
  on-surface: '#1e1b16'
  on-surface-variant: '#4c4639'
  inverse-surface: '#33302a'
  inverse-on-surface: '#f7f0e7'
  outline: '#7e7667'
  outline-variant: '#cfc5b4'
  surface-tint: '#725b1d'
  primary: '#725b1d'
  on-primary: '#ffffff'
  primary-container: '#8d7433'
  on-primary-container: '#080500'
  inverse-primary: '#e2c37a'
  secondary: '#695d40'
  on-secondary: '#ffffff'
  secondary-container: '#efdeb9'
  on-secondary-container: '#6e6144'
  tertiary: '#4a6245'
  on-tertiary: '#ffffff'
  tertiary-container: '#637b5c'
  on-tertiary-container: '#f8fff0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdf94'
  primary-fixed-dim: '#e2c37a'
  on-primary-fixed: '#251a00'
  on-primary-fixed-variant: '#594404'
  secondary-fixed: '#f2e1bc'
  secondary-fixed-dim: '#d5c5a1'
  on-secondary-fixed: '#231b04'
  on-secondary-fixed-variant: '#50462a'
  tertiary-fixed: '#cfeac5'
  tertiary-fixed-dim: '#b3ceaa'
  on-tertiary-fixed: '#0b2009'
  on-tertiary-fixed-variant: '#364d31'
  background: '#fff8f2'
  on-background: '#1e1b16'
  surface-variant: '#e9e1d9'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

# Design System Document

## Brand & Style
The design system embraces a **Modern Corporate** style with a refined, earthy fidelity. It relies on a balanced palette of muted gold, warm stone, and soft neutral tones, conveying reliability, clarity, and sophistication. The typography utilizes Inter across all weights, ensuring crisp legibility and a contemporary digital feel.

## Colors
The color system is built on a sophisticated, semantic foundation in light mode:
- **Primary (`#8d7433`)**: A distinguished, muted gold used for primary actions, key interactive elements, and focal points.
- **Secondary (`#837657`)**: An earthy, muted bronze-gray providing support for secondary actions and subtle containers.
- **Tertiary (`#3A5135`)**: A deep earthy green used sparingly for highlights, informational tags, and natural accents.
- **Neutral (`#7b766f`)**: A warm stone gray utilized for structural elements, typography, and background contrast.

## Typography
The typography stack relies exclusively on **Inter**, providing a clean, geometric, and highly legible interface across all form factors. 
- **Headlines** utilize higher weights (600) for strong structural hierarchy.
- **Body** text uses regular weights (400) optimized for long-form readability.
- **Labels** use medium weights (500) to ensure UI elements, buttons, and form controls stand out appropriately.

## Layout & Spacing
The layout uses a structured, fluid grid system with consistent margins (`2rem`) and responsive gutters (`1.5rem`). Component spacing follows a modular rhythm defined by the `space-*` scale, ensuring predictable whitespace and breathable layouts across mobile, tablet, and desktop views.

## Elevation & Depth
Depth is communicated through subtle tonal layering and low-contrast outlines rather than heavy drop shadows. Surfaces use light stone and white variations against the neutral background to separate structural zones, maintaining a clean, modern aesthetic.

## Shapes
The design system employs a **Rounded** shape language (`roundedness: 2`). Standard UI elements feature a baseline 0.5rem corner radius, while larger containers (`rounded-lg`, `rounded-xl`) scale up to 1rem and 1.5rem, respectively. This gives cards, inputs, and buttons a friendly, approachable, yet professional geometry.

## Components
- **Buttons:** Feature rounded corners (0.5rem radius) with the primary gold (`#8d7433`) for main actions and neutral borders for secondary actions.
- **Input Fields:** Clean bordered containers with Inter body text and soft focus states utilizing the primary color.
- **Cards:** Elevated or outlined containers using the rounded shape language to group related content cleanly.
- **Chips & Badges:** Compact elements utilizing secondary and tertiary accents for status and categorization.