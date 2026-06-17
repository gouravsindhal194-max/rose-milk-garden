---
name: Petal & Cream
colors:
  surface: '#fff8f7'
  surface-dim: '#ebd5d7'
  surface-bright: '#fff8f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff0f1'
  surface-container: '#ffe9eb'
  surface-container-high: '#fae3e5'
  surface-container-highest: '#f4dddf'
  on-surface: '#25181a'
  on-surface-variant: '#594143'
  inverse-surface: '#3b2d2f'
  inverse-on-surface: '#ffecee'
  outline: '#8c7073'
  outline-variant: '#e0bec1'
  surface-tint: '#b3234a'
  primary: '#af2148'
  on-primary: '#ffffff'
  primary-container: '#d13c5f'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb2bc'
  secondary: '#70585b'
  on-secondary: '#ffffff'
  secondary-container: '#f8d8db'
  on-secondary-container: '#755d5f'
  tertiary: '#5e5b59'
  on-tertiary: '#ffffff'
  tertiary-container: '#777471'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9dd'
  primary-fixed-dim: '#ffb2bc'
  on-primary-fixed: '#400012'
  on-primary-fixed-variant: '#910034'
  secondary-fixed: '#fbdbde'
  secondary-fixed-dim: '#debfc2'
  on-secondary-fixed: '#281719'
  on-secondary-fixed-variant: '#574144'
  tertiary-fixed: '#e7e1de'
  tertiary-fixed-dim: '#cbc5c2'
  on-tertiary-fixed: '#1d1b19'
  on-tertiary-fixed-variant: '#494644'
  background: '#fff8f7'
  on-background: '#25181a'
  surface-variant: '#f4dddf'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 120px
---

## Brand & Style
The design system is centered on a "Botanical Premium" aesthetic—a fusion of modern minimalism with the soft, organic textures of rose petals and chilled milk. It evokes a sense of refreshing luxury, targeted at a discerning consumer who values health, purity, and sensory delight. 

The visual language is characterized by **airy minimalism** and **glassmorphism**, utilizing semi-transparent layers to mimic the condensation on a cold bottle and the delicate translucency of a rose petal. The interface should feel light, breathable, and calm, prioritizing high-quality lifestyle imagery and generous negative space to let the product's natural color palette shine.

## Colors
The palette is derived directly from the visual essence of rose-infused milk:
- **Primary (Vibrant Rose):** Used sparingly for calls to action, active states, and key branding moments. It provides the "pop" of a fresh petal.
- **Secondary (Soft Petal):** A gentle pink used for backgrounds, subtle highlights, and secondary UI elements.
- **Tertiary (Creamy White):** The base surface color, warmer than pure white to reflect the richness of milk.
- **Neutral (Deep Rose-Gray):** Used for typography and iconography to ensure legibility while maintaining the warm, organic feel of the palette. 

Use light, semi-transparent overlays of the secondary color to create depth without introducing heavy shadows.

## Typography
The typography pairing balances contemporary character with clinical clarity. **Plus Jakarta Sans** provides a friendly yet sophisticated tone for headings, with slightly rounded terminals that mirror the fluid nature of the product. **Manrope** is used for body text and functional labels, chosen for its exceptional readability and modern, balanced proportions.

Hierarchy is maintained through tight tracking in headlines for a "editorial" feel, contrasted with generous line-height in body copy to enhance the "airy" brand pillar.

## Layout & Spacing
This design system employs a **fluid grid** with significant horizontal margins to create a "contained luxury" feel. On desktop, the 12-column layout uses wide gutters (24px) and expansive outer margins (120px) to center the content as a premium focal point. 

The spacing rhythm follows a strict 8px base unit. To achieve the "fresh and airy" look, the system favors "L" and "XL" spacing between major sections, ensuring that UI elements never feel crowded. Content should "float" on the Creamy White background, using the layout to guide the eye through a serene storytelling journey.

## Elevation & Depth
Depth is created through **Soft Tonal Layering** and **Backdrop Blurs** rather than traditional black shadows.
- **Surfaces:** Floating cards use a very subtle Rose-tinted shadow (Primary color at 8% opacity) with a large blur radius (32px) to simulate a soft glow.
- **Glassmorphism:** Navigation bars and modal overlays utilize a `blur(20px)` effect with a semi-transparent White (80% opacity) fill to mimic frosted glass.
- **Depth Hierarchy:** Higher elevation levels are indicated by a slight increase in the intensity of the Rose-tinted glow and a move toward pure White from Creamy White.

## Shapes
The shape language is "Organic Geometric." While the grid provides structure, the elements themselves feature high corner radii to reflect the softness of rose petals and the viscosity of milk. 
- **Small elements (Checkboxes, Tags):** 0.5rem radius.
- **Standard elements (Buttons, Inputs):** 1rem (Rounded-lg).
- **Large containers (Cards, Modals):** 1.5rem (Rounded-xl).
- **Accent shapes:** Occasionally, perfectly circular "pill" shapes are used for badges to break the monotony of rectangles.

## Components
- **Buttons:** Primary buttons are solid Vibrant Rose with white text, featuring a 1rem corner radius. Secondary buttons use a Rose-tinted ghost style with a 1px border and 1rem radius.
- **Input Fields:** Backgrounds are slightly darker than the page surface (Secondary pink at 10% opacity) with a soft-focus border on active states.
- **Cards:** Cards are pure White with the signature "Rose Glow" shadow and 1.5rem rounded corners. They should have generous internal padding (32px).
- **Chips/Badges:** Use the "Pill" shape with a Soft Petal background and Deep Rose text for a delicate, informative look.
- **Interactive States:** Hovering over elements should trigger a subtle upward float (2-4px) and a deepening of the backdrop blur, reinforcing the "airy" feel.