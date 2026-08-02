---
name: Vintage Editorial System
colors:
  surface: '#fff8f2'
  surface-dim: '#e1d9cf'
  surface-bright: '#fff8f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2e8'
  surface-container: '#f5ede3'
  surface-container-high: '#efe7dd'
  surface-container-highest: '#e9e1d7'
  on-surface: '#1e1b15'
  on-surface-variant: '#48454f'
  inverse-surface: '#343029'
  inverse-on-surface: '#f8f0e5'
  outline: '#797580'
  outline-variant: '#cac4d0'
  surface-tint: '#62578c'
  primary: '#62578c'
  on-primary: '#ffffff'
  primary-container: '#9b8ec7'
  on-primary-container: '#322658'
  inverse-primary: '#ccbefa'
  secondary: '#466368'
  on-secondary: '#ffffff'
  secondary-container: '#c6e5eb'
  on-secondary-container: '#4a676d'
  tertiary: '#6a577a'
  on-tertiary: '#ffffff'
  tertiary-container: '#a48eb5'
  on-tertiary-container: '#392748'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e7deff'
  primary-fixed-dim: '#ccbefa'
  on-primary-fixed: '#1e1244'
  on-primary-fixed-variant: '#4a3f72'
  secondary-fixed: '#c9e8ee'
  secondary-fixed-dim: '#adccd2'
  on-secondary-fixed: '#001f24'
  on-secondary-fixed-variant: '#2e4b50'
  tertiary-fixed: '#f1dbff'
  tertiary-fixed-dim: '#d6bee7'
  on-tertiary-fixed: '#241433'
  on-tertiary-fixed-variant: '#523f61'
  background: '#fff8f2'
  on-background: '#1e1b15'
  surface-variant: '#e9e1d7'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 84px
    fontWeight: '700'
    lineHeight: 90px
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.1em
  quote:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 36px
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
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style

This design system is built for a creative developer portfolio that balances technical proficiency with a high-fidelity, editorial aesthetic. The brand personality is "Whimsical Professional"—combining the structured reliability of a senior developer with the expressive, tactile warmth of vintage print media.

The visual style is a fusion of **Editorial Minimalism** and **Retro-Modernism**. It utilizes expansive negative space, high-contrast serif typography, and decorative elements like scalloped edges and vertical stripes to evoke a "scrapbook" or boutique agency feel. The interface should feel like a physical object—textured, layered, and curated.

Key stylistic pillars include:
- **Framed Imagery:** All visual assets are treated as physical prints, often with decorative borders or offset containers.
- **Graphic Rhythm:** Use of repetitive patterns (stripes) and organic dividers (scallops) to break content sections.
- **Tactile Details:** Subtle grain and paper textures applied to backgrounds to soften the digital edge.

## Colors

The palette is a sophisticated "Pastel-Academic" mix. The foundation is built on a warm, paper-like neutral (`#F2EAE0`) which prevents the interface from feeling clinical.

- **Primary & Tertiary (Purple/Lavender):** Used for key branding elements, focus states, and decorative section backgrounds.
- **Secondary (Teal):** Used as a cooling counterpoint to the purples, ideal for secondary buttons or informational callouts.
- **Teal Accents:** The darker teal (`#007979`) is reserved for high-contrast text or borders on light backgrounds, ensuring accessibility.
- **Peach Accents:** These serve as subtle highlights or "inner-container" fills to add depth and warmth to the layout.

## Typography

The typography strategy relies on the tension between a high-contrast, dramatic Serif and a functional, grounded Sans-Serif.

- **Headlines:** `Playfair Display` is the centerpiece. It should be used with tight letter-spacing in larger sizes. For a truly "editorial" look, use "Sentence case" rather than "Title Case" for long headlines.
- **Body Text:** `Work Sans` provides excellent legibility at smaller scales and maintains a professional, modern developer vibe.
- **Labels:** Small caps and increased tracking (letter-spacing) are used for navigation and category tags to differentiate them from body copy.

## Layout & Spacing

This design system uses a **Fixed Grid** approach for desktop to maintain the "editorial" feel, transitioning to a fluid model for mobile.

- **Grid:** 12-column grid for desktop with 24px gutters. Elements should often "break" the grid slightly (e.g., images overlapping the edge of a text column) to create a more organic, scrapbook-like composition.
- **Rhythm:** Large vertical gaps (`section-gap`) are essential to emphasize the vintage aesthetic. 
- **Section Dividers:** Instead of straight lines, use scalloped SVG paths or "ticking stripe" borders to separate major content areas.
- **Mobile:** On mobile devices, the 120px section gap should scale down to 64px, and margins should tighten to 20px to maximize screen real estate while keeping the "framed" look.

## Elevation & Depth

This system avoids realistic shadows in favor of **Tonal Layers** and **Graphic Depth**.

- **Stacked Layers:** Depth is created by layering different colored containers. For example, a Teal image frame might sit atop a Lavender background with a slight offset, creating a "physical" paper overlap effect.
- **Borders as Depth:** Use 1px or 2px solid borders in a slightly darker shade than the background (e.g., `#007979` on top of `#B4D3D9`) to define edges without using shadows.
- **Framing:** Significant elements (like portfolio pieces) should be housed in "Frames"—containers with thicker borders (4px+) and generous internal padding, mimicking a matted picture frame.

## Shapes

The shape language is primarily **Soft** and structured. 

- **Primary Radius:** A consistent 0.25rem (4px) radius is applied to buttons and inputs to give them a slightly "stamped" appearance without being overly bubbly.
- **Scalloped Edges:** Used for top or bottom edges of full-width sections. These should be subtle, repeating curves.
- **Stripe Patterns:** Vertical 1px stripes can be used as decorative fills for secondary background areas to add texture.
- **Image Masks:** Images should occasionally use unique masks, such as a "postage stamp" edge or a soft-cornered frame.

## Components

### Buttons
- **Primary:** Solid `#9B8EC7` with white text. 1px solid border of a darker purple. Sharp or slightly rounded corners.
- **Secondary:** Transparent background with a 2px `#007979` border and matching text color.
- **Style:** Use "lifted" hover states where the button moves 2px up and 2px left, with a solid "drop-shadow" border appearing behind it to simulate a 3D physical press.

### Cards & Frames
- Portfolio cards should feature a wide "matting" (padding: 32px) and a thin border. 
- Descriptions within cards should use the `label-md` style for headers and `body-md` for descriptions.

### Input Fields
- Use the `#F2EAE0` background with a bottom-only border of `#007979` to keep them feeling like a stationery form. 
- Focus states should change the background to `#FFF0E4`.

### Chips & Tags
- Pill-shaped (`rounded-xl`) with `#B4D3D9` background and `#007979` text. No borders. Used for tech stack tags or categories.

### Decorative Dividers
- Vertical stripes of alternating `#F2EAE0` and `#FFE0C5` used as sidebars or small decorative "tape" elements on the corners of images.