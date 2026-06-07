---
name: Haam Secure System
colors:
  surface: '#10131b'
  surface-dim: '#10131b'
  surface-bright: '#363942'
  surface-container-lowest: '#0b0e16'
  surface-container-low: '#181c23'
  surface-container: '#1c2028'
  surface-container-high: '#272a32'
  surface-container-highest: '#31353d'
  on-surface: '#e0e2ed'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e0e2ed'
  inverse-on-surface: '#2d3039'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#53e16f'
  on-secondary: '#003911'
  secondary-container: '#05b046'
  on-secondary-container: '#003a11'
  tertiary: '#ffb4aa'
  on-tertiary: '#690003'
  tertiary-container: '#ff5545'
  on-tertiary-container: '#5c0002'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#72fe88'
  secondary-fixed-dim: '#53e16f'
  on-secondary-fixed: '#002107'
  on-secondary-fixed-variant: '#00531c'
  tertiary-fixed: '#ffdad5'
  tertiary-fixed-dim: '#ffb4aa'
  on-tertiary-fixed: '#410001'
  on-tertiary-fixed-variant: '#930005'
  background: '#10131b'
  on-background: '#e0e2ed'
  surface-variant: '#31353d'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 30px
  body-md:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 34px
    fontWeight: '700'
    lineHeight: 42px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  margin-main: 24px
  gutter: 16px
  touch-target-min: 44px
  card-padding: 20px
---

## Brand & Style
The design system is engineered for **Haam**, a premium cybersecurity application. The brand persona is "The Silent Guardian": authoritative, impenetrable, yet approachable and protective. The target audience spans from tech-savvy professionals to elderly users requiring high accessibility, necessitating a UI that feels both cutting-edge and intuitively safe.

The design style is **Glassmorphism / iOS-Modern**. It leverages high-quality background blurs, frosted glass (acrylic) surfaces, and vibrant ambient light leaks to create a sense of depth and physical presence. This aesthetic mirrors the iOS 17/18 Control Center, using translucency to maintain context while focusing the user on critical security tasks.

## Colors
This design system utilizes a deep **Midnight Navy** as its foundational canvas to evoke stability and security. 

- **Safe Blue (#007AFF):** Used for primary actions, navigation, and neutral-positive states.
- **Active Mint (#34C759):** Reserved for "Protected" states, successful scans, and active security toggles.
- **Alert Red (#FF3B30):** Exclusively for threats, expired licenses, or critical system breaches.
- **Surface Strategy:** Surfaces are not solid colors but layers of semi-transparent white/silver. Use a `backdrop-filter: blur(20px)` on all card elements to achieve the "frosted" effect. High-contrast white text is mandatory for legibility against the dark navy background.

## Typography
The typography system prioritizes extreme legibility and "at-a-glance" comprehension. **Plus Jakarta Sans** is used for headlines to provide a modern, slightly soft feel that prevents the "technical" app from feeling cold. **Inter** handles body and label text for its exceptional clarity in RTL (Arabic) and LTR environments.

- **Scale:** Sizes are intentionally larger than standard OS defaults to support accessibility.
- **RTL Support:** Ensure line heights are generous (1.5x minimum) to accommodate Arabic diacritics without clipping.
- **Contrast:** High-emphasis text should use pure white (`#FFFFFF`), while secondary text uses a 60% opacity white.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a focus on generous whitespace to reduce cognitive load. 

- **Margins:** 24px side margins on mobile to ensure content doesn't feel cramped against the screen edge.
- **RTL Logic:** The layout must mirror perfectly for Arabic. Icons indicating "forward" (like arrows) must be flipped.
- **Touch Targets:** A strict minimum of 44x44px for all interactive elements, though 56px is preferred for primary security toggles.
- **Desktop/Tablet:** Use a centered max-width container of 1024px. On wider screens, cards reflow into a 2 or 3-column masonry-style grid inspired by the macOS Dashboard.

## Elevation & Depth
Depth is created through **Stacking and Blur**, not traditional black shadows.

- **Tiers:**
  - **Level 0 (Base):** Midnight Navy background with subtle radial gradients of Blue/Mint in corners to simulate ambient light.
  - **Level 1 (Cards):** 8% White fill, 20px Backdrop Blur, 1px white border at 15% opacity.
  - **Level 2 (Modals/Popovers):** 12% White fill, 40px Backdrop Blur, subtle outer glow matching the accent color (Safe Blue or Mint).
- **Glass Effect:** Use "Inner Shadows" (white, 10% opacity, 1px offset) to create a "beveled edge" look on glass cards, enhancing the tactile feel.

## Shapes
The shape language is defined by "Squircle" geometries consistent with iOS. 

- **Primary Cards:** Use `rounded-xl` (1.5rem / 24px) to create a friendly, modern container.
- **Buttons & Toggles:** Use `rounded-lg` (1rem / 16px) or full pill-shape for small utility chips.
- **Consistency:** Avoid sharp corners entirely to maintain the "Soft Guardian" brand persona.

## Components
- **Glass Cards:** The primary container. Must include a 1px border (`#FFFFFF` at 15% opacity) to ensure the edge is visible against the dark background.
- **Circular Progress Rings:** Used for "Security Score" or "Scan Progress." Use a thick 8px stroke. The background track should be `rgba(255,255,255,0.1)` and the active track should use a gradient of Safe Blue to Mint Green.
- **Large Toggles:** Mimic the iOS Control Center switches but larger. The "On" state should glow slightly with the accent color.
- **Security Chips:** Small status indicators (e.g., "VPN Active"). Use a pill shape with a semi-transparent background and a leading dot icon.
- **Input Fields:** Minimalist design—only a bottom border or a very subtle glass fill. Labels should always be visible above the field (never just placeholders) for accessibility.
- **Action Buttons:** High-contrast solid fills for primary actions (Safe Blue). Secondary actions use the "Ghost Glass" style (transparent with a 1px border).