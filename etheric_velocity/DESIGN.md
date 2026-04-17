# Design System Strategy: The Ethereal Concierge

## 1. Overview & Creative North Star

This design system is built upon the "Creative North Star" of **The Ethereal Concierge**. In an industry often cluttered with dense grids and heavy borders, this system prioritizes breathing room, depth, and a sense of effortless movement. It transforms the utilitarian act of "booking a ticket" into a high-end, editorial experience.

We break the standard "template" look by utilizing **Intentional Asymmetry**. Instead of rigid, centered containers, we use oversized typography offsets and overlapping glass layers to guide the eye. The UI should never feel like a series of boxes; it should feel like a curated arrangement of fine paper and frosted glass resting on a bed of soft, ambient light.

---

## 2. Color & Surface Philosophy

The palette transitions from a deep, authoritative Indigo (`primary`) to an organic, success-driven Green (`secondary`), anchored by a sophisticated neutral scale.

### The "No-Line" Rule
To maintain a premium, custom feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined through:
*   **Background Shifts:** Transitioning from `surface` to `surface_container_low`.
*   **Tonal Transitions:** Using `surface_bright` to elevate a header above a `surface_dim` body.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack. Importance is communicated through "Nesting":
1.  **Base Layer:** `surface` (#f7f9fb) or `surface_dim`.
2.  **Section Layer:** `surface_container_low` for large content blocks.
3.  **Interactive Layer:** `surface_container_lowest` (#ffffff) for primary cards and input areas to create a "lifted" effect.

### The "Glass & Gradient" Rule
Floating elements (modals, navigation bars, hover cards) must utilize **Glassmorphism**. Apply a semi-transparent `surface_container` color with a `backdrop-filter: blur(20px)`. 
*   **Signature Textures:** For Hero sections or primary CTAs, use a subtle linear gradient from `primary` (#4648d4) to `primary_container` (#6063ee) at a 135-degree angle to provide "visual soul."

---

## 3. Typography: The Editorial Voice

We utilize a high-contrast scale to separate "Information" from "Experience."

*   **Display & Headlines (`plusJakartaSans`):** These are our "Editorial" voices. Use `display-lg` and `headline-md` with tight letter-spacing (-0.02em) to create an authoritative, premium look.
*   **Body & Utility (`inter`):** Used for legibility and data. `body-md` is the workhorse for ticket details, while `label-sm` is reserved for micro-copy and metadata.

The hierarchy is designed to be "Top-Heavy." Large, bold headlines should be paired with significantly smaller, well-spaced body text to create the "Luxurious White Space" characteristic of high-end digital journals.

---

## 4. Elevation & Depth: Tonal Layering

Traditional drop shadows are a fallback, not a standard. We achieve depth through the **Layering Principle**.

*   **Tonal Stacking:** Place a `surface_container_lowest` card on a `surface_container_low` background. This creates a natural "step-up" without visual noise.
*   **Ambient Shadows:** Where floating is required (e.g., a "Confirm Booking" FAB), use a shadow with a blur radius of 32px or higher, set to 6% opacity of the `on_surface` color tinted with `primary`. It should feel like a glow, not a smudge.
*   **The Ghost Border:** If accessibility requires a stroke (e.g., in Dark Mode), use `outline_variant` at 15% opacity. Never use 100% opaque strokes.
*   **Glass Depth:** Layering a glass element over a `primary` gradient creates a 3D "Frosted" effect that signals a high-priority interaction.

---

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `xl` (1.5rem/24px) rounded corners. Text is `on_primary`.
*   **Secondary:** `surface_container_highest` background with `primary` text. No border.
*   **Glass (Tertiary):** Semi-transparent `surface_variant` with a 12px blur. Used for "Cancel" or "Back" actions on image backgrounds.

### Cards & Lists
*   **No Dividers:** Forbid the use of line dividers. Use `md` (0.75rem) vertical spacing or a shift from `surface_container_lowest` to `surface_container` to separate ticket entries.
*   **Radius:** Use `xl` (1.5rem) for main container cards and `lg` (1rem) for nested elements (like seat selections).

### Input Fields
*   **Floating State:** Inputs should use `surface_container_low`. On focus, they transition to `surface_container_lowest` with a "Ghost Border" of `primary` at 20% opacity.
*   **Typography:** Labels use `label-md` in `on_surface_variant`.

### Special Component: The "Live" Ticket
*   A glassmorphic container (`surface_container_low` at 80% opacity) with a `primary` gradient "glow" behind the QR code section. This uses the `xl` corner radius and `plusJakartaSans` for the flight/event number.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins (e.g., 80px left, 40px right) on web to create an editorial layout.
*   **Do** use `primary_fixed` for subtle highlight backgrounds behind text to add emphasis without weight.
*   **Do** embrace "Active Empty Space." If a screen only has one ticket, let it sit in the center with 100px of padding.

### Don’t:
*   **Don’t** use black (#000000) for shadows or text. Use `on_surface` (#191c1e).
*   **Don’t** use 1px dividers to separate list items; let the white space do the work.
*   **Don’t** use "Standard" 4px or 8px corners. This system begins at 12px (`md`) and peaks at 24px (`xl`) to maintain its "soft-minimalist" soul.
*   **Don't** use pure white backgrounds in Dark Mode. Transition to `surface_dim` and `surface_container` variants to maintain the glass effect.

---