# Artifact Format Templates

## Brand Guidelines Template

```markdown
# Brand Guidelines: [Product/Brand Name]

## Brand Personality
**Core Traits:** [3-5 personality adjectives]
**Brand Voice:** [Description of how the brand communicates — formal/casual, technical/accessible, etc.]
**Emotional Goal:** [How users should feel when using the product]

### Personality Spectrum
[Position the brand on relevant spectrums:]
- Playful ←——●———→ Serious
- Casual ←———●——→ Formal
- Bold ←——●———→ Restrained
- Innovative ←●————→ Traditional

## Color System

### Primary
| Token | Hex | RGB | Usage |
|---|---|---|---|
| color-primary | #XXXXXX | rgb(X, X, X) | Primary actions, key brand moments |
| color-primary-light | #XXXXXX | rgb(X, X, X) | Hover states, backgrounds |
| color-primary-dark | #XXXXXX | rgb(X, X, X) | Active states, text on light |

### Secondary
| Token | Hex | RGB | Usage |
|---|---|---|---|
| color-secondary | #XXXXXX | rgb(X, X, X) | Secondary actions, accents |

### Neutrals
| Token | Hex | RGB | Usage |
|---|---|---|---|
| color-neutral-900 | #XXXXXX | rgb(X, X, X) | Primary text |
| color-neutral-700 | #XXXXXX | rgb(X, X, X) | Secondary text |
| color-neutral-500 | #XXXXXX | rgb(X, X, X) | Placeholder text, borders |
| color-neutral-300 | #XXXXXX | rgb(X, X, X) | Dividers, disabled elements |
| color-neutral-100 | #XXXXXX | rgb(X, X, X) | Backgrounds, cards |
| color-neutral-50 | #XXXXXX | rgb(X, X, X) | Page background |

### Semantic
| Token | Hex | Usage |
|---|---|---|
| color-success | #XXXXXX | Positive outcomes, confirmations |
| color-warning | #XXXXXX | Caution states, non-critical alerts |
| color-error | #XXXXXX | Errors, destructive actions |
| color-info | #XXXXXX | Informational messages, help |

### Contrast Validation
| Combination | Ratio | AA Normal | AA Large | AAA |
|---|---|---|---|---|
| Primary on white | X.XX:1 | Pass/Fail | Pass/Fail | Pass/Fail |
| White on primary | X.XX:1 | Pass/Fail | Pass/Fail | Pass/Fail |
| Neutral-900 on neutral-50 | X.XX:1 | Pass/Fail | Pass/Fail | Pass/Fail |

## Typography

### Typefaces
- **Primary:** [Font name] — [why it was chosen, what it communicates]
- **Secondary:** [Font name] — [why, when to use]
- **Monospace:** [Font name] — [for code, data]

### Type Scale
| Level | Size | Weight | Line Height | Usage |
|---|---|---|---|---|
| Display | Xpx / Xrem | Weight | X | Hero headlines |
| H1 | Xpx / Xrem | Weight | X | Page titles |
| H2 | Xpx / Xrem | Weight | X | Section headings |
| H3 | Xpx / Xrem | Weight | X | Subsection headings |
| H4 | Xpx / Xrem | Weight | X | Card headings |
| Body | Xpx / Xrem | Weight | X | Default text |
| Body Small | Xpx / Xrem | Weight | X | Secondary content |
| Caption | Xpx / Xrem | Weight | X | Labels, metadata |
| Overline | Xpx / Xrem | Weight | X | Category labels |

## Logo

### Primary Logo
[Logo image or SVG]

### Usage Rules
- Minimum size: Xpx wide
- Clear space: X units around all sides
- Approved backgrounds: [list]
- Never: [list of don'ts]

### Variations
- Full logo (mark + wordmark)
- Mark only (for favicons, app icons, small spaces)
- Monochrome (for single-color contexts)
- Reversed (for dark backgrounds)

## Motion Design System

### Motion Personality
**Character:** [e.g., "Quick and confident — movements are decisive, never sluggish"]
**Philosophy:** [e.g., "Motion guides attention and confirms actions. It never decorates."]

### Motion Types

**Productive Motion** — functional, keeps the user flowing
- Duration: [X-Xms]
- Easing: [curve description, e.g., "ease-out (0, 0, 0.3, 1)"]
- Examples: Dropdown open/close, toggle switch, tab change, tooltip appear

**Expressive Motion** — personality-rich, creates moments
- Duration: [X-Xms]
- Easing: [curve description, e.g., "ease-in-out (0.4, 0, 0.2, 1)"]
- Examples: Page transition, onboarding step, success celebration, first-run reveal

### Timing Reference
| Interaction | Duration | Easing | Type |
|---|---|---|---|
| Button hover | Xms | [curve] | Productive |
| Dropdown open | Xms | [curve] | Productive |
| Modal appear | Xms | [curve] | Productive |
| Page transition | Xms | [curve] | Expressive |
| Success feedback | Xms | [curve] | Expressive |
| Loading spinner | continuous | linear | Productive |

### Motion Principles
1. [Principle 1 — e.g., "Purposeful: every animation serves a function"]
2. [Principle 2 — e.g., "Consistent: similar actions have similar motion"]
3. [Principle 3 — e.g., "Responsive: motion confirms user input immediately"]
4. [Principle 4 — e.g., "Accessible: all motion respects prefers-reduced-motion"]

## Imagery Direction
- **Photography style:** [e.g., "Natural light, candid, diverse subjects"]
- **Illustration style:** [e.g., "Flat with subtle texture, limited palette from brand colors"]
- **Iconography style:** [e.g., "Outlined, 2px stroke, rounded caps, 24x24 grid"]
```

---

## Sitemap Template (Mermaid)

```mermaid
flowchart TD
    Home["Home / Dashboard"]

    subgraph MainNav["Primary Navigation"]
        Projects["Projects"]
        Team["Team"]
        Reports["Reports"]
        Settings["Settings"]
    end

    Home --> Projects
    Home --> Team
    Home --> Reports
    Home --> Settings

    Projects --> ProjList["Project List"]
    Projects --> ProjDetail["Project Detail"]
    ProjDetail --> ProjTasks["Tasks"]
    ProjDetail --> ProjFiles["Files"]
    ProjDetail --> ProjTimeline["Timeline"]

    Settings --> Profile["Profile"]
    Settings --> Billing["Billing"]
    Settings --> Integrations["Integrations"]
```

Conventions:
- Use descriptive node names, not page IDs
- Group related pages in subgraphs
- Show navigation depth clearly
- Annotate with actor access if different areas serve different actors

---

## User Flow Template (Mermaid)

```mermaid
flowchart TD
    Start([User lands on Dashboard])
    Start --> ViewList[View candidate list]
    ViewList --> SelectCandidate[Select candidate]
    SelectCandidate --> ViewProfile[View candidate profile]
    ViewProfile --> Decision{Profile complete?}
    Decision -->|Yes| Review[Review qualifications]
    Decision -->|No| RequestInfo[Show incomplete data warning]
    RequestInfo --> Review
    Review --> Score[Enter screening score]
    Score --> Decide{Advance or reject?}
    Decide -->|Advance| Advance[Move to interview stage]
    Decide -->|Reject| Reject[Mark as rejected]
    Advance --> Confirm([Confirmation shown])
    Reject --> Confirm
```

Conventions:
- Round-edged boxes `([text])` for start/end points
- Rectangles `[text]` for screens/views
- Diamonds `{text}` for decision points
- Label edges with conditions
- Reference the source use case and story

---

## Interaction Specification Template

```markdown
## Component: [Component Name]

**Context:** [Where this component appears in the product]
**Purpose:** [What it enables the user to do]
**Related Story:** [Story ID reference]

### States
| State | Visual Description | Trigger |
|---|---|---|
| Default | [describe appearance] | Initial render |
| Hover | [describe change] | Mouse enters element |
| Active/Pressed | [describe change] | Mouse down |
| Focused | [describe change] | Keyboard focus |
| Disabled | [describe change] | [condition] |
| Loading | [describe change] | Action in progress |
| Error | [describe change] | Validation failure |
| Empty | [describe change] | No data available |

### Interactions
| Trigger | Action | Feedback | Motion |
|---|---|---|---|
| Click | [what happens] | [what user sees] | [timing, easing] |
| Keyboard Enter | [what happens] | [what user sees] | [timing, easing] |
| Keyboard Escape | [what happens] | [what user sees] | [timing, easing] |

### Responsive Behavior
| Breakpoint | Behavior |
|---|---|
| Desktop (>1024px) | [behavior] |
| Tablet (768-1024px) | [behavior] |
| Mobile (<768px) | [behavior] |

### Accessibility
- **Role:** [ARIA role]
- **Keyboard:** [keyboard interaction pattern]
- **Announcement:** [what screen readers announce]
```

---

## Design Token File Template (JSON)

```json
{
  "color": {
    "primitive": {
      "blue-50": "#EFF6FF",
      "blue-500": "#3B82F6",
      "blue-700": "#1D4ED8",
      "gray-50": "#F9FAFB",
      "gray-100": "#F3F4F6",
      "gray-500": "#6B7280",
      "gray-900": "#111827",
      "red-500": "#EF4444",
      "green-500": "#22C55E",
      "amber-500": "#F59E0B"
    },
    "semantic": {
      "primary": "{color.primitive.blue-500}",
      "primary-hover": "{color.primitive.blue-700}",
      "background": "{color.primitive.gray-50}",
      "surface": "#FFFFFF",
      "text-primary": "{color.primitive.gray-900}",
      "text-secondary": "{color.primitive.gray-500}",
      "border": "{color.primitive.gray-100}",
      "error": "{color.primitive.red-500}",
      "success": "{color.primitive.green-500}",
      "warning": "{color.primitive.amber-500}"
    }
  },
  "typography": {
    "fontFamily": {
      "primary": "Inter, system-ui, sans-serif",
      "mono": "JetBrains Mono, monospace"
    },
    "fontSize": {
      "xs": "0.75rem",
      "sm": "0.875rem",
      "base": "1rem",
      "lg": "1.125rem",
      "xl": "1.25rem",
      "2xl": "1.5rem",
      "3xl": "1.875rem",
      "4xl": "2.25rem"
    },
    "fontWeight": {
      "regular": 400,
      "medium": 500,
      "semibold": 600,
      "bold": 700
    },
    "lineHeight": {
      "tight": 1.25,
      "normal": 1.5,
      "relaxed": 1.75
    }
  },
  "spacing": {
    "unit": "4px",
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px",
    "2xl": "48px",
    "3xl": "64px"
  },
  "radius": {
    "sm": "4px",
    "md": "8px",
    "lg": "12px",
    "xl": "16px",
    "full": "9999px"
  },
  "shadow": {
    "sm": "0 1px 2px rgba(0, 0, 0, 0.05)",
    "md": "0 4px 6px rgba(0, 0, 0, 0.07)",
    "lg": "0 10px 15px rgba(0, 0, 0, 0.1)"
  },
  "motion": {
    "duration": {
      "instant": "0ms",
      "fast": "150ms",
      "normal": "250ms",
      "slow": "400ms",
      "expressive": "600ms"
    },
    "easing": {
      "productive": "cubic-bezier(0, 0, 0.3, 1)",
      "expressive": "cubic-bezier(0.4, 0, 0.2, 1)",
      "entrance": "cubic-bezier(0, 0, 0.2, 1)",
      "exit": "cubic-bezier(0.4, 0, 1, 1)"
    }
  }
}
```

---

## Accessibility Audit Report Template

```markdown
# Accessibility Audit Report: [Product Name]

**Date:** [Date]
**Standard:** WCAG 2.1 Level AA
**Scope:** [What was evaluated]

## Summary
- **Critical issues:** [count]
- **Major issues:** [count]
- **Minor issues:** [count]
- **Overall compliance:** [Pass / Partial / Fail]

## Findings

### Critical

#### [FINDING-ID]: [Short description]
- **WCAG Criterion:** [e.g., 1.4.3 Contrast (Minimum)]
- **Location:** [Where in the product]
- **Description:** [What the issue is]
- **Impact:** [Who is affected and how]
- **Recommendation:** [How to fix it]
- **Current:** [Current state, e.g., "3.2:1 contrast ratio"]
- **Required:** [Required state, e.g., "4.5:1 minimum"]

### Major
[Same format]

### Minor
[Same format]

## Recommendations Summary
| Priority | Finding | Fix Effort | Impact |
|---|---|---|---|
| Critical | [finding] | [Low/Med/High] | [who benefits] |
```

---

## Component Documentation Template

```markdown
## [Component Name]

**Atomic Level:** [Atom / Molecule / Organism]
**Purpose:** [What this component does and when to use it]

### Variants
| Variant | Description | When to Use |
|---|---|---|
| Primary | [describe] | [use case] |
| Secondary | [describe] | [use case] |
| Ghost | [describe] | [use case] |

### Props
| Prop | Type | Default | Description |
|---|---|---|---|
| label | string | required | Button text |
| variant | enum | "primary" | Visual style |
| size | enum | "md" | sm, md, lg |
| disabled | boolean | false | Prevents interaction |
| loading | boolean | false | Shows loading indicator |
| icon | string | null | Leading icon name |

### States
[Visual reference showing all states: default, hover, active, focused, disabled, loading]

### Accessibility
- **Role:** button
- **Keyboard:** Enter/Space to activate, Tab to focus
- **ARIA:** aria-disabled when disabled, aria-busy when loading
- **Focus:** Visible focus ring, 2px offset, meets 3:1 contrast

### Motion
- **Hover:** Background color shift, [duration]ms [easing]
- **Press:** Scale to 0.98, [duration]ms [easing]
- **Loading:** Spinner rotation, continuous, linear

### Usage Guidelines
- Use Primary for the single most important action on a screen
- Use Secondary for supporting actions
- Never place two Primary buttons side by side
- Minimum touch target: 44x44px
```

---

## Design Handoff Summary Template

```markdown
# Design Handoff: [Product Name]

## Overview
[Brief summary of the product, its users, and the design approach taken]

## How to Use This Package
This design package works alongside:
- **PM Handoff Package** — requirements, use cases, user stories, acceptance criteria
- **Architecture Output** (when available) — technical structure and infrastructure decisions

Together, these three packages give engineering everything needed to build the product.

## Package Contents
1. [Brand Guidelines](./brand-guidelines.md)
2. [Information Architecture](./information-architecture.md)
3. [Screen Designs](./screens/) — [list key screens]
4. [Design System](./design-system/)
   - [Component Library](./design-system/components.md)
   - [Design Tokens](./design-system/tokens.json)
5. [Interaction Specifications](./interaction-specs.md)
6. [Accessibility Requirements](./accessibility.md)
7. [Assets](./assets/) — logos, icons, fonts

## Requirements Traceability
| PM Artifact | Design Artifact | Screen(s) | Notes |
|---|---|---|---|
| UC-X: [name] | [screen/component] | [list] | [notes] |
| Story S-X.X | [screen state] | [list] | [notes] |

## Key Design Decisions
| Decision | Rationale | Impact |
|---|---|---|
| [decision] | [why] | [what it affects] |

## Open Design Questions
| # | Question | Context | Recommendation |
|---|---|---|---|
| 1 | [question] | [context] | [your suggestion] |
```
