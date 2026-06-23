---
name: AIMO-Cloud Intelligence System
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
  secondary: '#e9b3ff'
  on-secondary: '#510074'
  secondary-container: '#7d01b1'
  on-secondary-container: '#e5a9ff'
  tertiary: '#00dce5'
  on-tertiary: '#003739'
  tertiary-container: '#00a1a7'
  on-tertiary-container: '#002f32'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#f6d9ff'
  secondary-fixed-dim: '#e9b3ff'
  on-secondary-fixed: '#310048'
  on-secondary-fixed-variant: '#7200a3'
  tertiary-fixed: '#63f7ff'
  tertiary-fixed-dim: '#00dce5'
  on-tertiary-fixed: '#002021'
  on-tertiary-fixed-variant: '#004f53'
  background: '#10131b'
  on-background: '#e0e2ed'
  surface-variant: '#31353d'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1600px
  gutter: 24px
---

## Brand & Style
The design system embodies a "Command Center" aesthetic—fusing high-fidelity academic precision with futuristic cloud infrastructure. It is designed for elite technical operators who require an environment that feels both intellectually rigorous and technologically advanced.

The visual style is **Futuristic Glassmorphism** layered over a **Deep Dark** foundation. It prioritizes data density without sacrificing clarity, using translucent surfaces and light-emitting accents to simulate a sophisticated heads-up display (HUD). The emotional response should be one of total control, absolute security, and autonomous intelligence.

## Colors
The palette is rooted in the deep void of `#0A0E14`, providing a high-contrast foundation for luminous accents.

*   **Primary (Deep Blue & Cyan):** Represents the core infrastructure and stability of the cloud. Cyan is used for "active" energy states and data flow.
*   **Secondary (Intelligence Purple):** Reserved for AI-driven insights, machine learning nodes, and autonomous decision-making features.
*   **Accents (Hyper Green):** Used exclusively for system health, security clearance, and positive status indicators.
*   **Neutral (Slate/Navy):** Grayscale values are tinted with blue to maintain a cohesive atmospheric depth across all UI layers.

## Typography
The typography strategy employs a triple-font hierarchy to balance editorial clarity with technical precision.

1.  **Geist (Headlines):** A modern, geometric sans-serif that feels engineered and futuristic. Used for high-level dashboard titles.
2.  **Inter (Body):** The workhorse for high-density information. Its readability ensures that complex cloud configurations remain legible.
3.  **JetBrains Mono (Metrics & Labels):** Provides the "academic/scientific" character. All data points, coordinates, and system logs must use this monospaced font to signify raw, unadulterated data.

## Layout & Spacing
This design system utilizes a **12-column fluid grid** with strict adherence to a 4px baseline shift. 

Layouts are structured into "Panels." Left-side navigation is persistent and narrow, maximizing the horizontal workspace for data visualization. Content is organized into modular widgets that can span 3, 4, 6, or 12 columns. 

For mobile, the layout collapses into a single-column stack, with complex charts replaced by simplified sparklines to maintain performance. Large 3D visualizations are hidden on small screens in favor of tabular data.

## Elevation & Depth
Depth is created through **Glassmorphism** and **Backdrop Blurs** rather than traditional drop shadows.

*   **Base Layer:** Darkest level (#0A0E14), representing the background environment.
*   **Surface Layer:** Semi-transparent Navy (#161B22 at 80% opacity) with a 20px backdrop blur.
*   **High Elevation:** Elements like modals or active tooltips use a lighter blue tint and a subtle 1px "inner glow" border to simulate a light-catching glass edge.
*   **Glow Effects:** Critical alerts or AI insights use "Ambient Glows"—soft, diffused radial gradients of Cyan or Purple behind the component to suggest it is emitting light.

## Shapes
The shape language is "Industrial Precision." Elements use a **Soft (0.25rem)** corner radius to feel modern but maintain a structural, architectural integrity. Sharp corners are avoided to prevent a "retro-brutalist" feel, but large "Pill" shapes are also avoided as they appear too consumer-oriented. 

Buttons and input fields use a consistent 4px radius. Large container panels may use an 8px radius to softly frame the data within.

## Components

*   **Glassmorphism Cards:** Must feature a 1px border with a linear gradient (top-left to bottom-right) from white at 10% opacity to white at 0% opacity.
*   **High-Tech Gauges:** Circular progress indicators should use a segmented stroke rather than a solid line to mimic a digital readout.
*   **Animated Data Connectors:** Lines between nodes should feature "pulse" animations—small Cyan dots moving along the path to indicate active data transfer.
*   **3D Pareto Fronts:** Visualizations showing trade-offs between AI performance and resource cost must use semi-transparent 3D meshes with wireframe overlays.
*   **Buttons:** Primary buttons use a solid Cyan-to-Blue gradient. Secondary buttons are "Ghost" style with a Cyan border and monospaced text.
*   **Radar Charts:** Used for security auditing, featuring a soft Purple fill with a 20% opacity and high-contrast vertices.