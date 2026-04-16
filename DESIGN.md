# Design System Document: Kinetic Precision

## 1. Overview & Creative North Star
**Creative North Star: "The Pulse of Innovation"**

This design system moves away from the static, "templated" feel of traditional giveaway pages. Instead, it adopts a high-energy, editorial aesthetic that balances the urgency of a sweepstakes with the premium engineering of the Samsung brand. We are not just building a form; we are building an event. 

The system utilizes **Kinetic Asymmetry**—where elements overlap, typography breaks traditional grid boundaries, and depth is created through tonal layers rather than lines. This creates a "propulsive" user experience that guides the eye naturally toward the conversion goal with a sense of high-stakes momentum.

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is rooted in Samsung’s corporate heritage but injected with high-energy "Secondary" reds and "Tertiary" greens to drive action.

*   **Primary (Samsung Deep Blue):** Use `primary` (#bcc3ff) and `primary_container` (#1428a0) to establish brand authority.
*   **Secondary (Urgency Red):** `secondary_container` (#e60012) is our "Urgency Engine." Use it for countdown timers and high-priority alerts.
*   **Tertiary (Conversion Green):** `tertiary` (#66df75) is reserved exclusively for the final conversion step.
*   **Surface Hierarchy (The Depth Engine):**
    *   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. To separate the "Product Specs" from the "Entry Form," shift the background from `surface` (#131313) to `surface_container_low` (#1b1b1b).
    *   **Surface Nesting:** Use `surface_container_high` (#2a2a2a) for interactive cards. Placing a `surface_container_highest` element inside a `surface_container_low` section creates a natural "lift" that feels premium and tactile.
*   **The Glass & Gradient Rule:** For the Hero section, use a linear gradient transitioning from `primary_container` to `surface`. Floating entry cards should use Glassmorphism: `surface_variant` at 60% opacity with a `24px` backdrop-blur to allow the high-energy background to bleed through.

## 3. Typography: Editorial Authority
We utilize a dual-sans-serif approach to balance modern tech aesthetics with high-speed readability.

*   **The "Impact" Scale (Plus Jakarta Sans):** Used for all `display` and `headline` roles. These should be set with tight letter-spacing (-0.02em) to feel "heavy" and urgent. 
    *   *Directorial Note:* Use `display-lg` for the "S25" product name, allowing the text to partially overflow the container for an editorial, high-fashion look.
*   **The "Utility" Scale (Inter):** Used for `title`, `body`, and `label` roles. Inter provides the necessary "Trust" factor. Use `body-lg` for the value proposition to ensure maximum clarity on mobile devices.
*   **Urgency Styling:** Titles using `secondary_container` (Red) should be paired with `label-md` in all caps to denote "Limited Time" or "Remaining Slots."

## 4. Elevation & Depth: Tonal Layering
In this design system, shadows are atmospheric, not structural.

*   **The Layering Principle:** Depth is achieved by "stacking" tones. A `surface_container_lowest` card sitting on a `surface_bright` background creates a "sunken" interactive field, perfect for input forms.
*   **Ambient Shadows:** For the main Galaxy S25 product image, use an extra-diffused shadow. 
    *   *Spec:* `0px 20px 50px rgba(0, 0, 0, 0.3)`. No hard edges.
*   **The Ghost Border:** If a form field requires a boundary, use `outline_variant` (#454653) at **15% opacity**. It should be felt, not seen.
*   **Kinetic Overlaps:** Elements like the S25 handset should physically overlap the transition between two surface tiers (e.g., sticking out from the `surface` hero into the `surface_container` feature list) to break the "boxed-in" feel.

## 5. Components: Conversion-Optimized
### Buttons
*   **Primary CTA (Green):** Use `tertiary` (#66df75) with `on_tertiary` (#00390f) text.
    *   *Styling:* `xl` roundedness (0.75rem). Use a subtle inner glow (top-down white gradient at 10% opacity) to give it a "pressed hardware" feel.
*   **Urgency Button (Red):** Use `secondary_container`. Reserved for "Claim Now" or "Last Chance" prompts.

### Cards & Lists
*   **Standard Cards:** Forbid divider lines. Use `surface_container_high` backgrounds and separate content using the `1.5rem` spacing scale.
*   **The "Feature" Chip:** Small, `full` rounded (pills) using `primary_container`. Use these to highlight specs like "Snapdragon 8 Gen 4" or "200MP Camera."

### Input Fields
*   **Stateful Inputs:** Normal state uses `surface_container_lowest`. Focus state shifts to `surface_container_highest` with a 1px "Ghost Border" of `surface_tint`.
*   **Error State:** Use `error` (#ffb4ab) for helper text and a subtle `error_container` glow behind the input field.

### Specialized Components
*   **The Countdown Ticker:** A floating bar using `secondary_container` (Red) with a `surface_variant` glass backdrop. Positioned at the bottom of the viewport to maintain persistent urgency.
*   **Trust Bar:** A horizontal scroll of partner logos using `on_surface_variant` at 40% opacity to ensure they are present but don't distract from the CTA.

## 6. Do’s and Don’ts
### Do:
*   **Do** use asymmetrical layouts where the product image breaks the container grid.
*   **Do** use high-contrast type scales (pairing `display-lg` with `body-sm`) to create a sophisticated hierarchy.
*   **Do** utilize white space as a structural element—trust the background shifts to define the layout.

### Don't:
*   **Don't** use 100% opaque black for shadows.
*   **Don't** use "default" blue links. All interactive elements must adhere to the `primary` or `tertiary` tokens.
*   **Don't** use divider lines. If the layout feels cluttered, increase the padding between surface tiers instead of adding a line.
*   **Don't** use "Rounded Scale: none" unless it's for a full-bleed background image. Everything interactive should have at least `sm` roundedness to feel modern and "Samsung-esque."