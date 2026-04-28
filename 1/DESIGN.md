---
name: Wufeng Harvest
colors:
  surface: '#fff8f5'
  surface-dim: '#e1d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2ed'
  surface-container: '#f5ece7'
  surface-container-high: '#efe6e2'
  surface-container-highest: '#e9e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#58423a'
  inverse-surface: '#34302c'
  inverse-on-surface: '#f8efea'
  outline: '#8c7168'
  outline-variant: '#e0c0b5'
  surface-tint: '#a93702'
  primary: '#a93702'
  on-primary: '#ffffff'
  primary-container: '#f26b38'
  on-primary-container: '#561700'
  inverse-primary: '#ffb59c'
  secondary: '#3a6847'
  on-secondary: '#ffffff'
  secondary-container: '#bcefc5'
  on-secondary-container: '#406e4d'
  tertiary: '#605e5b'
  on-tertiary: '#ffffff'
  tertiary-container: '#969490'
  on-tertiary-container: '#2e2d2a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcf'
  primary-fixed-dim: '#ffb59c'
  on-primary-fixed: '#380c00'
  on-primary-fixed-variant: '#822800'
  secondary-fixed: '#bcefc5'
  secondary-fixed-dim: '#a1d2aa'
  on-secondary-fixed: '#00210d'
  on-secondary-fixed-variant: '#225031'
  tertiary-fixed: '#e6e2dd'
  tertiary-fixed-dim: '#c9c6c1'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#484743'
  background: '#fff8f5'
  on-background: '#1e1b18'
  surface-variant: '#e9e1dc'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-edge: 40px
  stack-sm: 4px
  stack-md: 12px
  stack-lg: 24px
---

## Brand & Style

This design system is built for the student community of Chaoyang University, focusing on the vibrant food scene of Wufeng. The brand personality is "The Helpful Senior"—knowledgeable, welcoming, and reliable. It aims to evoke a sense of local discovery and the comfort of a good meal after a long day of classes.

The chosen style is **Modern Corporate with Tactile Warmth**. It leverages a clean, structured layout to ensure high utility (finding food quickly) while softening the edges with organic colors and subtle depth to prevent the interface from feeling clinical. The aesthetic balances the efficiency of a map-based tool with the editorial feel of a high-end food magazine.

## Colors

The palette is rooted in the "Harvest" concept, utilizing colors that naturally trigger appetite and a sense of freshness.

*   **Primary (Zesty Orange):** Used for primary actions, map markers, and highlights. It represents energy and warmth.
*   **Secondary (Botanical Green):** Used for "open" status indicators, health-conscious categories, and secondary navigational elements.
*   **Tertiary (Cream Parchment):** The primary background color. It is softer than pure white, reducing eye strain and providing a "cafe menu" feel.
*   **Neutral (Charcoal):** Used for high-contrast typography and borders to ensure legibility and a professional finish.

## Typography

This design system utilizes a pairing of **Epilogue** and **Plus Jakarta Sans**. 

**Epilogue** provides a stylish, geometric, and slightly editorial character for headlines, making restaurant names and section headers feel distinct and curated. 

**Plus Jakarta Sans** is used for all functional text. Its soft, rounded terminals complement the warm brand personality while maintaining exceptional legibility at small sizes, which is critical for map labels and restaurant meta-data. All labels should use a slight tracking (letter-spacing) increase to enhance clarity.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop to maintain an editorial, controlled feel. 

*   **Grid:** A 12-column grid with 24px gutters. 
*   **Sidebar/Map Split:** On the main discovery page, the map is pinned to the right (spanning 7-8 columns), while a scrollable feed of restaurant cards sits on the left (spanning 4-5 columns).
*   **Rhythm:** We use an 8px base unit. Vertical rhythm is strictly enforced to ensure that even with heavy content, the interface feels "clean" and organized. Large sections are separated by 80px to 120px to provide significant visual breathing room.

## Elevation & Depth

To maintain a modern and clean aesthetic, this design system avoids heavy, traditional shadows. Instead, it utilizes **Tonal Layering and Ambient Diffusion**:

*   **Level 0 (Background):** The Tertiary Cream color (#F9F5F0).
*   **Level 1 (Cards/Sheets):** Pure White (#FFFFFF) surfaces with a very soft, high-diffusion shadow (0px 4px 20px, 4% opacity Charcoal). 
*   **Level 2 (Hover/Active):** The shadow deepens slightly (8% opacity), and a 1px border in a lightened Neutral tint is added to define the shape.
*   **Interactive Overlays:** Map tooltips and pop-ups use a subtle backdrop blur (10px) to separate themselves from the complex map details underneath.

## Shapes

The shape language is **Rounded**, reflecting the friendly and approachable nature of a student-led project. 

*   **Restaurant Cards:** Use `rounded-lg` (1rem) for the main container and `rounded-md` (0.5rem) for image placeholders within the cards.
*   **Buttons & Inputs:** Use `rounded-lg` (1rem) to create a soft, clickable appearance that isn't as aggressive as a full pill shape.
*   **Map Markers:** Custom pins should be teardrop-shaped with a rounded top to echo the primary shape language.

## Components

### Restaurant Cards
The core of the experience. Cards feature a 16:9 image placeholder at the top. Content below includes the restaurant name (Headline-MD), a row of "Category Chips," and a "Distance/Rating" footer. Use a horizontal layout for desktop results and vertical for mobile.

### Chips (Tags)
Small, secondary-colored containers used for food categories (e.g., "Noodles," "Budget-Friendly"). Use a 10% opacity version of the Secondary Green with solid green text for a "soft" high-contrast look.

### The Embedded Map
The map should use a custom-styled base (Mapbox/Google) that desaturates natural greens and blues to let the Primary Orange markers pop. Use "Cluster" components for high-density areas near the university gates.

### Buttons
Primary buttons are solid Primary Orange with white text. Secondary buttons are outlined (Charcoal) with no fill, changing to a light Tertiary fill on hover.

### Professional Footer
A 4-column layout on a Neutral (#2D2926) background. Typography here shifts to White or light-grey. Include sections for "About the Map," "Submit a Spot," and "Student Union Links."

### Input Fields
Search bars should be oversized (48px height) with a leading icon. Use the Tertiary color as the fill and a 1px border that turns Primary Orange on focus.