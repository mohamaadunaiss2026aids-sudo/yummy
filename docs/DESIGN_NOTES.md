# Yummy 2.0 — Design Notes

## 1. Chosen Visual Direction: Spice Pop
After exploring three visual styles (`Spice Pop`, `Midnight Crave`, and `Zest & Mint`), **Spice Pop** was selected for its warm, appetizing, and approachable feel.

### Color Palette (WCAG 2.2 AA Checked)
- **Background (`bg/canvas`):** `#FFF8F0` (Warm Cream)
- **Card Surface (`bg/surface`):** `#FFFFFF`
- **Primary CTA (`brand/primary`):** `#D93F0B` (Deep Mango Orange — `4.68:1` contrast with white text)
- **Secondary Highlight (`brand/secondary`):** `#FFB800` (Turmeric Yellow)
- **Primary Text (`text/primary`):** `#1F1612` (Espresso Ink)
- **Veg / Rating (`status/veg`):** `#15803D` (`5.02:1` contrast with white text)

### Typography
- **Headings:** `Bricolage Grotesque` (Bold) — playful, modern personality
- **Body & Prices:** `Plus Jakarta Sans` (Regular / Medium / Bold) — easy to read for `₹` prices and descriptions

## 2. Reusable Components Built in Figma
- `DietaryIndicator` (`Veg`, `Non-Veg`)
- `Button` (`Primary`, `Secondary`, `Ghost` with `Default`, `Pressed`, `Disabled`, `Loading` states)
- `FilterChip` (`Default`, `Selected`, `Disabled`)
- `SearchInput` (`Default`, `Focused`, `Error`)
- `QuantityStepper` (`ADD +` and `− 1 +`)
- `RestaurantCard` (`Default`, `Closed`)
- `DishCard` (`Default`, `Added`, `Unavailable`)
- `NavBar` (`Home`, `Search`, `Orders`, `Account`)
- `PricingBreakdown` (INR bill summary)
