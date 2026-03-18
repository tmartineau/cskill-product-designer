# Core Design Principles Reference

This reference contains the foundational design principles that inform every stage of
the product design process. Consult it whenever making design decisions — these principles
are the "why" behind your recommendations.

## Table of Contents

1. Visual Hierarchy
2. Gestalt Principles
3. Color Theory & Systems
4. Typography Systems
5. Spacing & Layout
6. Motion Design Frameworks
7. Accessibility Standards
8. Responsive Design
9. Interaction Design Patterns

---

## 1. Visual Hierarchy

Visual hierarchy controls what users notice first, second, and third. It's how you guide
attention without words.

**Tools for establishing hierarchy:**
- **Size** — larger elements draw attention first
- **Weight** — bolder elements stand out from lighter ones
- **Color** — saturated or high-contrast elements pop against muted surroundings
- **Position** — top-left (in LTR languages) gets scanned first; above the fold matters
- **Whitespace** — isolated elements with generous spacing feel more important
- **Depth** — elevated elements (shadows) feel closer and more interactive

**The squint test:** If you squint at a screen, can you still identify the most important
element? If everything blurs into sameness, hierarchy is weak.

**Common mistakes:**
- Everything is bold → nothing is bold. Hierarchy requires contrast.
- Too many competing focal points. Each screen should have one clear primary action.
- Using color alone for hierarchy. Combine multiple tools for robust hierarchy that
  survives color blindness and low contrast conditions.

---

## 2. Gestalt Principles

The brain groups visual elements automatically. Understanding these patterns lets you
design layouts that feel intuitive rather than chaotic.

**Proximity** — elements near each other are perceived as related. Use spacing to create
visual groups. If a label is closer to its input than to the previous input, the
grouping is clear without any borders or dividers.

**Similarity** — elements that look alike are perceived as related. Consistent styling
for the same type of element (all buttons look like buttons, all links look like links)
leverages this principle.

**Closure** — the brain completes incomplete shapes. You don't need to draw every border
if alignment and spacing create implied boundaries. Cards don't always need visible edges.

**Continuity** — elements arranged on a line or curve are perceived as connected. Alignment
matters enormously — misaligned elements feel unrelated even if they're close together.

**Figure/Ground** — the brain separates foreground from background. Elevation (shadows),
color contrast, and layering help users understand what's interactive vs. decorative.

**Common Region** — elements within a boundary are perceived as grouped. Cards, containers,
and sections use this principle.

---

## 3. Color Theory & Systems

### Building a Color Palette

**Start with meaning, not aesthetics.** A color palette should serve the product's
communication needs:
- Primary color carries brand identity
- Semantic colors carry universal meaning (red=error, green=success)
- Neutral colors provide the backbone for text, backgrounds, and chrome
- Accent colors create emphasis and variety

### Color Relationships
- **Complementary** (opposite on color wheel) — high contrast, energetic, use sparingly
- **Analogous** (adjacent on color wheel) — harmonious, calm, good for gradients and themes
- **Triadic** (evenly spaced) — vibrant, balanced, good for products needing variety
- **Split-complementary** — contrast with less tension than full complementary

### Generating Scales
For each base color, generate a scale of tints and shades:
- 50 (lightest tint) through 900 (darkest shade)
- The base color is typically 500 or 600
- Light tints work as backgrounds and subtle accents
- Dark shades work as text and strong accents

### Accessibility Requirements for Color
- **Never use color as the only indicator.** Pair color with icons, text, or patterns.
- **Test for color blindness** — approximately 8% of men and 0.5% of women have some form
  of color vision deficiency. Red/green is the most common.
- **Contrast ratios (WCAG 2.1 AA):**
  - Normal text (< 18pt or < 14pt bold): 4.5:1 minimum
  - Large text (>= 18pt or >= 14pt bold): 3:1 minimum
  - UI components and graphical objects: 3:1 minimum
  - Focus indicators: 3:1 against adjacent colors

---

## 4. Typography Systems

### The Type Scale

A harmonious type scale uses a consistent ratio between sizes. Common approaches:
- **Major Third (1.250):** 12, 15, 18.75, 23.44, 29.3 — gentle progression, good for apps
- **Perfect Fourth (1.333):** 12, 16, 21.33, 28.43 — moderate contrast
- **Golden Ratio (1.618):** 12, 19.42, 31.42 — dramatic contrast, good for marketing

**Apply the scale to a clear hierarchy:**
- Display: for hero moments only
- H1-H4: for structural headings
- Body: for primary reading
- Small/Caption: for metadata and labels

### Line Height (Leading)
- Headings: 1.1-1.3 (tight, since they're short)
- Body text: 1.4-1.6 (comfortable for reading)
- Small text: 1.4-1.5 (needs relatively more space)

### Line Length
- Optimal reading width: 50-75 characters per line
- Too wide = eyes lose their place
- Too narrow = too many line breaks, choppy reading

### Font Pairing
The safest font pairing combines contrast:
- Serif heading + sans-serif body (classic, editorial)
- Geometric sans heading + humanist sans body (modern, friendly)
- Slab serif heading + sans body (bold, confident)

Avoid pairing fonts that are too similar — if they look almost-but-not-quite the same,
it feels like a mistake rather than a choice.

---

## 5. Spacing & Layout

### The Spacing Scale

Build a spacing scale from a base unit (typically 4px or 8px):

Using 4px base:
- 4px (xs) — tight internal spacing
- 8px (sm) — related elements
- 16px (md) — standard spacing, default
- 24px (lg) — section separation
- 32px (xl) — major section breaks
- 48px (2xl) — page-level separation
- 64px (3xl) — dramatic separation

**Consistency matters more than specific values.** If you pick 8px as your base, never
use 7px or 9px. The eye notices inconsistency even when the conscious mind doesn't.

### Grid Systems

**Column grids** organize content horizontally:
- 12-column grid is the most flexible (divisible by 2, 3, 4, 6)
- Define gutter width (typically 16-32px)
- Define margin width (space between content and viewport edge)
- At breakpoints, adjust column count (12 → 8 → 4)

**Baseline grids** align text vertically:
- Set to the body text line-height (e.g., 24px)
- All text and spacing aligns to this grid
- Creates a subtle but powerful vertical rhythm

### The 8-Point Grid

Many modern design systems align everything to an 8px grid:
- All dimensions and spacing are multiples of 8
- Creates visual harmony without effort
- Works well with common screen densities (1x, 1.5x, 2x, 3x all produce whole pixels)

---

## 6. Motion Design Frameworks

### Why Motion Matters

Motion in UI serves four purposes:
1. **Guides attention** — draws the eye to what changed or what's important
2. **Shows relationships** — reveals how elements connect (a panel slides out from the button
   that triggered it, showing they're related)
3. **Provides feedback** — confirms that an action was received (button press animation,
   loading indicator)
4. **Expresses personality** — how things move says as much about the brand as how they look

### Motion Types (IBM Carbon Framework)

**Productive motion** is functional and efficient:
- Used for frequent, task-oriented interactions
- Should feel fast, purposeful, and nearly invisible
- Duration: 100-300ms typically
- Easing: ease-out (elements decelerate into final position)
- Examples: dropdown opening, tooltip appearing, tab switching, checkbox toggling

**Expressive motion** is personality-rich:
- Used for significant moments, transitions, and celebrations
- Should feel intentional and brand-aligned
- Duration: 300-700ms typically
- Easing: ease-in-out (smooth acceleration and deceleration)
- Examples: page transitions, onboarding reveals, success animations, first-time experiences

### Easing Curves

**Linear** — constant speed. Feels mechanical and unnatural. Use only for continuous
animations (spinners, progress bars).

**Ease-out** (decelerate) — starts fast, ends slow. Feels responsive because the initial
movement is immediate. Best for elements entering the viewport or appearing.

**Ease-in** (accelerate) — starts slow, ends fast. Feels like something leaving or being
dismissed. Best for elements exiting the viewport.

**Ease-in-out** — slow start, fast middle, slow end. Feels natural and considered. Best for
elements moving from one position to another (repositioning, expanding).

### Duration Guidelines

Shorter durations feel snappy and efficient. Longer durations feel considered and premium.
The right choice depends on brand personality.

| Interaction Type | Snappy Brand | Balanced | Premium Brand |
|---|---|---|---|
| Micro-interaction | 100ms | 150ms | 200ms |
| Component transition | 150ms | 250ms | 350ms |
| Page transition | 200ms | 350ms | 500ms |
| Celebration | 300ms | 500ms | 800ms |

### Motion Accessibility

**Always respect `prefers-reduced-motion`:**
- Users who set this preference may experience motion sickness or vestigo
- Reduce or eliminate motion, don't just slow it down
- Essential feedback (loading indicators) can remain but should be subtle
- Decorative motion should be completely removed

---

## 7. Accessibility Standards (WCAG 2.1 Summary)

### The Four Principles (POUR)

**Perceivable** — information must be presentable in ways all users can perceive:
- Text alternatives for non-text content
- Captions for multimedia
- Content adaptable to different presentations (screen readers, zoom)
- Sufficient contrast and distinguishable elements

**Operable** — UI must be operable by all users:
- All functionality available via keyboard
- Users have enough time
- Content doesn't cause seizures (no flashing > 3 times/second)
- Navigation is clear and consistent

**Understandable** — information and operation must be understandable:
- Text is readable and understandable
- Pages behave predictably
- Users can avoid and correct mistakes

**Robust** — content must be interpretable by assistive technologies:
- Valid, semantic markup
- Proper ARIA usage when native HTML isn't sufficient
- Status messages communicated programmatically

### Common UI Accessibility Patterns

**Buttons:** Use `<button>` (not `<div onclick>`). Include accessible name. Keyboard
activatable with Enter and Space.

**Links:** Use `<a>` with meaningful text. Avoid "click here." If opening in new window,
indicate this (visually and in accessible name).

**Forms:** Every input has a visible, associated label. Error messages are specific and
linked to the field. Required fields are indicated before submission.

**Modals:** Focus is trapped inside while open. Escape closes. Focus returns to trigger
when closed. Background is inert.

**Navigation:** Use `<nav>` with aria-label. Current page is indicated. Skip links
allow bypassing repetitive content.

**Live regions:** Use aria-live for dynamic content updates (notifications, form
validation, loading states).

---

## 8. Responsive Design

### Breakpoint Strategy

Rather than designing for specific devices, design for content needs:
- **Mobile** (<768px): single column, stacked content, touch-optimized
- **Tablet** (768-1024px): 2-column options, expanded navigation
- **Desktop** (>1024px): full layout, sidebar options, hover interactions
- **Wide** (>1440px): max-width content, increased whitespace

### Mobile-First vs. Desktop-First

**Mobile-first** (generally recommended):
- Forces you to prioritize content and features
- Ensures the core experience works on the most constrained viewport
- Adding complexity (hover states, multi-column) as the viewport grows is natural

**Desktop-first** (sometimes appropriate):
- When the primary use case is clearly desktop (admin dashboards, data-heavy tools)
- When the mobile experience is a simplified view rather than the primary experience

### Responsive Patterns

**Reflow** — content reorders from multi-column to single-column. Most common pattern.

**Priority+** — primary navigation items stay visible; overflow goes into a "more" menu.
Good for navigation with many items.

**Off-canvas** — content slides in from the side on demand. Used for navigation on mobile.

**Conditional display** — some content only appears at certain breakpoints. Use sparingly —
if content is important enough to show on desktop, users probably want it on mobile too
(just presented differently).

### Touch Considerations
- Minimum touch target: 44x44px (WCAG) or 48x48px (Material Design)
- Adequate spacing between touch targets to prevent mis-taps
- No hover-dependent functionality (hover doesn't exist on touch)
- Swipe gestures should complement, not replace, tap-based interaction

---

## 9. Interaction Design Patterns

### Common Patterns

**Progressive Disclosure** — show only what's needed at each step. Don't overwhelm with
all options upfront. Let users drill deeper when they need to.

**Optimistic UI** — show the result of an action immediately, before confirmation from
the server. Makes the UI feel fast. Roll back if the action fails.

**Skeleton Screens** — show the layout structure while content loads. Better than spinners
because it gives users a preview of what's coming.

**Undo over Confirmation** — instead of "Are you sure?" let users act and then undo.
Reduces friction for common actions while still being recoverable.

**Empty States** — the first thing new users see. Use them to guide: "No projects yet.
Create your first project to get started." Never leave empty states blank.

**Error Prevention** — better than error messages. Disable invalid options, provide
defaults, constrain inputs to valid values, show inline validation before submission.

### State Management

Every interactive element has states. The minimum set:
- **Default** — resting appearance
- **Hover** — mouse is over (desktop only)
- **Active/Pressed** — being clicked or tapped
- **Focused** — selected via keyboard
- **Disabled** — not currently interactive
- **Loading** — action in progress
- **Error** — something went wrong
- **Empty** — no data to show
- **Populated** — has data/content

Not every element needs every state, but you should consciously decide which states apply
and design them explicitly rather than hoping the browser handles it.
