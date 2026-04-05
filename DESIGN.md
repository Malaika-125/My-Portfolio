# Design System Document: The Editorial Developer Portfolio

## 1. Overview & Creative North Star: "The Digital Curator"

This design system is built upon the concept of **"The Digital Curator."** In a world of cluttered, loud portfolios, this system wins through silence, precision, and whitespace. It moves away from the "template" look of traditional developer sites by treating code and projects as high-end editorial content—similar to a luxury architectural digest or a premium print magazine.

**Creative North Star Principles:**
*   **Intentional Asymmetry:** Break the rigid 12-column grid. Use oversized margins and offset text blocks to guide the eye through a narrative rather than a list.
*   **Tonal Depth over Structural Lines:** We do not build "boxes." We layer surfaces. Hierarchy is communicated through subtle shifts in light and value, mimicking the way light hits physical paper.
*   **Typography as Hero:** Since this system prohibits images, typography must perform the heavy lifting. We use dramatic scale contrasts—pairing massive `display` headings with minuscule, high-tracking `labels` to create a sense of authority.

---

## 2. Colors & Surface Philosophy

The palette is a sophisticated range of cool slates (`primary`) and ethereal neutrals. 

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries are defined exclusively through:
1.  **Background Shifts:** Placing a `surface-container-low` section against a `background` base.
2.  **Negative Space:** Using the spacing scale to create "islands" of content.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of paper. 
*   **Base Layer:** `surface` (#f7f9fb)
*   **Secondary Layer:** `surface-container-low` (#f0f4f7) for large content areas.
*   **Interactive/Elevated Layer:** `surface-container-lowest` (#ffffff) for cards or floating navigation elements.

### The "Glass & Gradient" Rule
To prevent the UI from feeling "flat" or "cheap," use **Glassmorphism** for persistent elements like the navigation bar.
*   **Nav Blur:** `surface` at 80% opacity with a `backdrop-filter: blur(20px)`.
*   **Signature Textures:** For primary CTAs, do not use a flat hex. Use a linear gradient from `primary` (#515f74) to `primary-dim` (#455368) at a 135-degree angle to provide a "milled metal" sheen.

---

## 3. Typography

The system utilizes two typefaces: **Manrope** for structural impact and **Inter** for clinical readability.

*   **Display & Headlines (Manrope):** These are the "Art" of the site. Use `display-lg` for hero statements. Apply a slight negative letter-spacing (-0.02em) to headlines to give them a premium, "tucked" editorial feel.
*   **Body (Inter):** Reserved for technical descriptions and case studies. Inter’s tall x-height ensures readability even at `body-sm`.
*   **Labels (Inter):** Always uppercase with `0.1em` letter-spacing. Use these for categories (e.g., "01 / FRONTEND") to evoke a technical, blueprint-like aesthetic.

---

## 4. Elevation & Depth

Standard shadows are forbidden. We use "Atmospheric Depth."

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-highest` object behind a `surface-container-lowest` object. The delta in value creates a "natural" lift.
*   **Ambient Shadows:** If a floating element (like a mobile menu) requires a shadow, use: `box-shadow: 0 20px 40px rgba(42, 52, 57, 0.06)`. The shadow color is derived from `on-surface`, not pure black.
*   **The "Ghost Border" Fallback:** If a container absolutely requires a stroke for accessibility, use `outline-variant` (#a9b4b9) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Gradient of `primary` to `primary-dim`. White text (`on-primary`). Radius: `md` (0.375rem). No shadow.
*   **Secondary:** Ghost style. No background. `outline` stroke at 20% opacity. Text in `primary`.
*   **Tertiary/Link:** `label-md` uppercase text with a 1px underline that sits 4px below the baseline. The underline should animate its width on hover.

### Cards & Projects
*   **The Content Card:** A `surface-container-lowest` base. **Forbid dividers.** Group content using `body-lg` for the title and `label-sm` for tags. Use 48px of internal padding to maintain the "high-end" feel.
*   **Interactions:** On hover, a card should not "lift" with a shadow. Instead, it should transition its background to `surface-bright`.

### Input Fields
*   **Style:** Minimalist underline style. The field is a `surface-container-low` block with a 2px bottom-border of `outline-variant`.
*   **Focus State:** The bottom border transitions to `primary` with a subtle `surface-tint` glow.

### Signature Component: The "Metadata Rail"
For a developer portfolio, create a vertical "Metadata Rail" on the left or right of long-form text. Use `label-sm` to display technical specs (e.g., "STACK: REACT, TYPESCRIPT", "YEAR: 2024") in a vertical orientation.

---

## 6. Do’s and Don’ts

### Do
*   **DO** use extreme typographic scale. If a headline is `headline-lg`, the subtext should be `body-sm`. Contrast creates the premium feel.
*   **DO** use "Logical Spacing." If two elements are related, use 16px. If they are different sections, use 160px. Avoid "middle-ground" spacing which feels accidental.
*   **DO** use `primary-fixed-dim` for subtle background accents behind technical code snippets.

### Don’t
*   **DON'T** use icons unless they are razor-thin (1pt stroke) and match the `primary` color.
*   **DON'T** use 100% black. The darkest color should be `on-surface` (#2a3439).
*   **DON'T** use standard "cards" with heavy borders. If you can’t define a card through background color alone, the whitespace is insufficient.
*   **DON'T** use animations that bounce. Use "Cubic Bezier (0.2, 0, 0, 1)" for all transitions—it mimics the smooth, weighted feel of expensive hardware.