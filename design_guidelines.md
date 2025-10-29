# BMI Calculator Design Guidelines

## Design Approach
**Selected Approach:** Futuristic Utility Design with Material Design principles
**Justification:** User explicitly requested "clean and modern with futuristic UI style" - this is a utility-focused calculator where the interface should be visually striking while maintaining excellent usability.

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary):**
- Background Base: 222 20% 10% (deep charcoal)
- Surface: 222 18% 15% (elevated surface)
- Primary Gradient: 260 80% 55% → 200 80% 50% (purple to cyan)
- Accent: 180 70% 50% (cyan)
- Text Primary: 0 0% 95%
- Text Secondary: 0 0% 70%
- Error: 0 70% 55%
- Success: 142 70% 50%

**Category Colors:**
- Underweight: 210 80% 60% (light blue)
- Normal: 142 70% 50% (green)
- Overweight: 38 90% 55% (orange)
- Obese: 15 85% 55% (red-orange)
- Extreme Obesity: 0 70% 55% (red)

### B. Typography
- **Font Family:** 'Inter' or 'Poppins' from Google Fonts (modern, geometric)
- **Headings:** 
  - H1: 3rem (48px), font-weight 700, tracking tight
  - H2: 2rem (32px), font-weight 600
- **Body:** 1rem (16px), font-weight 400, line-height 1.6
- **Input Labels:** 0.875rem (14px), font-weight 500, uppercase tracking
- **Results Display:** 3rem (48px) for BMI value, 1.25rem for category

### C. Layout System
**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16, 20 (e.g., p-4, gap-8, mt-12)
- Container: max-w-md (448px) centered
- Section padding: py-20 for main area, py-8 for footer
- Component spacing: gap-6 between form elements, gap-4 within elements
- Border radius: rounded-2xl for cards, rounded-xl for inputs/buttons

### D. Component Library

**Calculator Card:**
- Centered card with gradient border effect
- Glass morphism background (backdrop-blur-xl with semi-transparent bg)
- Padding: p-8 to p-12
- Shadow: large, colored shadow matching gradient

**Input Fields:**
- Height: h-14 (56px) for comfortable touch targets
- Border: 2px solid with gradient on focus
- Rounded: rounded-xl
- Background: semi-transparent with backdrop blur
- Floating labels or top-aligned labels with subtle text
- Error states: red border, shake animation on invalid submit

**Calculate Button:**
- Full width (w-full)
- Height: h-14
- Gradient background matching primary gradient
- Bold text, uppercase tracking
- Hover: subtle scale and glow effect
- Active state: slightly pressed appearance

**Results Display:**
- Separate card that appears below calculator
- Large, bold BMI number (4rem size)
- Category name in matching color (from category colors)
- Brief description text in secondary color
- Border-left accent in category color (4px width)

**Validation Messages:**
- Inline below inputs in error color
- Small text (0.875rem)
- Icon prefix (alert triangle)

**Footer:**
- Fixed at page bottom
- Centered text, secondary color
- Small lock icon prefix
- Subtle border-top separator

### E. Visual Effects
- **Glassmorphism:** Backdrop blur on main calculator card
- **Gradient Borders:** Use pseudo-elements for gradient borders on cards
- **Subtle Glow:** Box-shadow with gradient colors on interactive elements
- **Focus States:** Clear ring with gradient color
- **Transitions:** 200ms ease-in-out for all state changes (no animations)

## Page Structure

**Layout:**
- Full viewport height with centered vertical alignment
- Dark gradient background (subtle, from deep purple to dark blue)
- Single centered column (max-w-md)

**Sections:**
1. **Header Area** (minimal)
   - Title: "BMI Calculator" in large, bold text with gradient text effect
   - Subtitle: Brief one-liner about health tracking

2. **Calculator Section** (main focus)
   - Glass-effect card containing the form
   - Two input fields stacked vertically (gap-6)
   - Calculate button below inputs
   - Validation messages inline with inputs

3. **Results Section** (conditional)
   - Appears below calculator after calculation
   - Animated slide-in appearance (simple, not distracting)
   - Clear visual hierarchy: BMI number → Category → Description

4. **Footer**
   - Sticky at bottom
   - Privacy message with lock icon
   - Subtle, non-intrusive design

## Accessibility & Usability
- Minimum touch target: 44px × 44px (inputs and button exceed this)
- High contrast text (WCAG AA compliant)
- Clear focus indicators with gradient rings
- Error messages associated with inputs via aria-describedby
- Semantic HTML with proper form structure
- Tab order follows visual flow

## Responsive Behavior
- Mobile (< 640px): Padding px-4, font sizes scale down slightly
- Tablet/Desktop: Full design as specified with px-6 padding
- Max container width maintains readability on large screens