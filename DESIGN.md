---
name: Ethereal Verdant Minimalism
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#424844'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#727973'
  outline-variant: '#c2c8c2'
  surface-tint: '#4a6455'
  primary: '#021b0f'
  on-primary: '#ffffff'
  primary-container: '#173023'
  on-primary-container: '#7d9987'
  inverse-primary: '#b1cdba'
  secondary: '#555f6d'
  on-secondary: '#ffffff'
  secondary-container: '#d6e0f1'
  on-secondary-container: '#596372'
  tertiary: '#001b0e'
  on-tertiary: '#ffffff'
  tertiary-container: '#103121'
  on-tertiary-container: '#779a85'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ccead6'
  primary-fixed-dim: '#b1cdba'
  on-primary-fixed: '#062014'
  on-primary-fixed-variant: '#334c3e'
  secondary-fixed: '#d9e3f4'
  secondary-fixed-dim: '#bdc7d8'
  on-secondary-fixed: '#121c28'
  on-secondary-fixed-variant: '#3e4755'
  tertiary-fixed: '#c6ebd3'
  tertiary-fixed-dim: '#abcfb8'
  on-tertiary-fixed: '#002112'
  on-tertiary-fixed-variant: '#2d4d3c'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  deep-forest: '#1A202C'
  slate-gray: '#4B5563'
  off-white: '#FDFDFD'
  muted-border: '#E2E8F0'
typography:
  display-lg:
    fontFamily: Newsreader
    fontSize: 48px
    fontWeight: '300'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Newsreader
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Newsreader
    fontSize: 28px
    fontWeight: '400'
    lineHeight: 36px
  headline-md:
    fontFamily: Newsreader
    fontSize: 24px
    fontWeight: '500'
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
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  gutter-desktop: 32px
  margin-desktop: 64px
  margin-mobile: 20px
  max-width: 1200px
---

## Brand & Style

This design system is defined by a philosophy of **Organic Minimalism**. It targets a sophisticated audience that values quiet luxury, intellectual depth, and environmental consciousness. The visual language balances the stoic permanence of a forest with the clinical precision of modern Swiss design.

The aesthetic leans heavily into **High-Contrast Minimalism**. It utilizes expansive white space (or deep obsidian space in dark mode) to allow serif typography to breathe. The emotional response should be one of "hushed authority"—calm, professional, and deeply rooted. Elements are structured with architectural rigor, avoiding unnecessary decoration in favor of meaningful hierarchy and tonal harmony.

## Colors

The palette is centered on a high-contrast relationship between **Deep Forest Green** and **Off-White**. This pairing evokes the clarity of an editorial publication while maintaining a unique brand identity through the green hue rather than traditional black.

- **Primary Contexts:** Use the Forest Green (`#173023`) for primary actions and prominent headlines to establish authority.
- **Secondary Accents:** Slate Gray (`#4B5563`) provides a neutral counterpoint, used for secondary information and utilitarian UI elements to prevent the green from overwhelming the experience.
- **Surface Strategy:** In Light Mode, surfaces utilize a tiered system of near-whites to create subtle separation without heavy shadows. In Dark Mode, the background shifts to a deep charcoal-green to maintain the "Verdant" essence while reducing eye strain.

## Typography

This design system utilizes a classic pairing of a literary serif and a technical sans-serif to create an "Editorial-Tech" hybrid feel.

- **Headlines (Newsreader):** Use the serif exclusively for headlines and display text. The `display-lg` tier should be used sparingly for hero sections, utilizing the light weight (300) to emphasize the "Ethereal" quality.
- **Body & UI (Hanken Grotesk):** All functional text, labels, and long-form body content use this sans-serif. Its clean, geometric nature ensures high legibility against the more decorative Newsreader.
- **Scaling:** On mobile devices, ensure headlines scale down to the `-mobile` variants to maintain readable line-lengths. Labels should always be in Hanken Grotesk with slight tracking (letter spacing) to improve glanceability.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model with generous margins to enforce the minimalist aesthetic.

- **The Grid:** A 12-column system is used for desktop, constrained to a `1200px` max-width. This ensures that on ultra-wide monitors, line lengths for the Newsreader body text remain optimal.
- **Spacing Rhythm:** All spacing (padding, margins, gap) must be multiples of the `8px` base unit.
- **Responsive Behavior:** 
    - **Desktop:** 64px outer margins with 32px gutters for a breezy, high-end feel.
    - **Tablet:** Margins reduce to 32px; gutters remain 24px.
    - **Mobile:** Transition to a 4-column fluid layout with 20px margins. Headlines should reflow to the mobile-specific typography tokens.

## Elevation & Depth

This design system avoids heavy, aggressive shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Tiering:** Depth is primarily communicated through color shifts. A background (`#f8f9fa`) may host a container (`#ffffff`) to indicate elevation.
- **Outlines:** Use 1px borders in `muted-border` (`#E2E8F0`) for cards and input fields. This creates a "flat-depth" look that feels architectural rather than skeuomorphic.
- **Interaction Shadows:** Only apply shadows on active interaction (e.g., hovering a card). When used, shadows must be extremely diffused: `0px 4px 20px rgba(23, 48, 35, 0.08)`, subtly tinted with the primary forest green to maintain color harmony.

## Shapes

The shape language is **Soft and Precise**. Elements use a `0.25rem` (4px) base radius. This minimal rounding provides a modern touch that prevents the UI from feeling sharp or aggressive, while still maintaining the serious, structured nature of the "Minimalist" brand.

- **Small Components:** Checkboxes and small buttons use the base `rounded` (4px).
- **Large Components:** Cards and modals may use `rounded-lg` (8px) to soften their larger footprint.
- **Pills:** Use `rounded-full` only for status chips or specific call-to-action buttons that need to stand out from the rectangular grid.

## Components

- **Buttons:** Primary buttons use a solid Forest Green fill with white Hanken Grotesk text. Secondary buttons use a Slate Gray outline with no fill. Always use `label-sm` for button text to ensure a refined, compact look.
- **Input Fields:** Use a subtle background fill of `surface-container` with a `muted-border` bottom-only or all-around stroke. Focus states should transition the border color to Forest Green.
- **Cards:** Cards should be border-heavy rather than shadow-heavy. Use the `off-white` background and a 1px `muted-border`.
- **Chips/Badges:** Use a "tinted" style—very light Forest Green background with dark Forest Green text. This provides a softer alternative to the high-contrast primary buttons.
- **Lists:** Separate list items with 1px hairlines. Use Newsreader for the list item titles and Hanken Grotesk for the supporting descriptions to create a rich editorial hierarchy.