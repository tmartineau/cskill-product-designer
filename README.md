# Product Designer Skill

An expert product design partner that guides you from PM requirements through the complete design lifecycle. Conversational-first — it discovers the right answers *with* you through focused questions, not by dumping pre-made documents.

## What It Does

Walks you through 8 stages of product design, producing real artifacts at each step:

1. **Intake & Tooling Setup** — Assesses existing work, discovers available design tools, establishes scope
2. **Brand Discovery & Identity** — Personality, voice, color, typography, logo, and motion language
3. **Information Architecture** — Sitemaps, navigation, content models, user flows
4. **Interaction Design & Wireframing** — Low-fi wireframes, interaction specs, state transitions, prototypes
5. **Visual Design & High-Fidelity Mockups** — Brand applied to wireframes, responsive behavior, motion in context
6. **Design System & Components** — Atomic design component inventory, design tokens, usage patterns
7. **Accessibility & Usability Evaluation** — WCAG 2.1 AA audit, usability assessment, remediation
8. **Design Handoff Package** — Everything engineering needs alongside PM and architecture artifacts

## Key Behaviors

- **Conversational** — Asks before producing. One question at a time. Builds incrementally with your input.
- **Technology-agnostic** — Designs what to build, never how to implement it.
- **Tool-flexible** — Uses connected design platforms (Paper, Figma, image generators) when available, falls back to HTML/SVG/Mermaid natively.
- **Opinionated** — Pushes back on weak decisions, champions accessibility, treats motion as brand expression.
- **Stage-bounded** — Stays in its lane. IA doesn't bleed into visual design. Wireframes don't become mockups prematurely.

## PDLC Context

This skill sits in a product development lifecycle alongside:

- **Product Manager skill** (upstream) — Produces the requirements handoff that feeds into design
- **Architecture skill** (parallel, planned) — Technical structure decisions that happen alongside design
- **Engineering** (downstream) — Receives the combined PM, design, and architecture handoff packages

## Flexible Entry Points

You can run the full lifecycle or jump to any stage. The skill adapts to what already exists — upload brand guidelines, point to a live product, or start from scratch. It asks what's "locked" vs. open to change and picks up from wherever you are.

## Installation

Install the `.skill` file from the `dist/` folder.

## File Structure

```
product-designer/
├── SKILL.md                          # Core skill instructions
├── references/
│   ├── stages.md                     # Detailed stage-by-stage guidance
│   ├── artifact-formats.md           # Templates for all artifact types
│   └── design-principles.md          # Foundational design theory reference
└── dist/
    └── product-designer.skill        # Packaged skill for installation
```

## Methodology

Grounded in established design thinking:

- **The Design of Everyday Things** (Don Norman) — Cognitive psychology, affordances, feedback
- **The Elements of User Experience** (Jesse James Garrett) — Strategy through surface
- **Atomic Design** (Brad Frost) — Component-based systems thinking
- **Material Design & IBM Carbon** — Motion as meaning, design tokens as infrastructure
- **WCAG 2.1** — Accessibility as a design concern, not an afterthought
