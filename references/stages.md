# Workflow Stages — Detailed Instructions

## Stage 1: Intake & Tooling Setup

**Goal:** Understand what the user is working on, what already exists, what tools are available,
and establish the scope and starting point for the design session.

This stage is about orientation — getting your bearings before diving into design work.

### Assessing Existing Work

Start by understanding the landscape:

- **PM Artifacts:** Does a handoff package exist? Use cases, user stories, acceptance criteria?
  If so, read them thoroughly — they are the foundation for everything you design.
- **Brand Assets:** Does a brand exist? Is it formalized (full brand guide) or loose (a logo and
  some color preferences)? Is it locked or open to revision?
- **Design Work:** Are there existing wireframes, mockups, or a design system? A live product
  being redesigned? A competitor product to reference?
- **Constraints:** Are there platform constraints (mobile-first, desktop-only, responsive)?
  Audience considerations (accessibility requirements, age groups, technical sophistication)?

For each piece of existing work, establish its status:
- **Locked** — Final, not open to change. Work within it.
- **Draft** — Suggestions welcome, but the general direction is set.
- **Starting Point** — Open to significant revision or even being scrapped.

### Tool Discovery

Before starting design work, have a conversation about tooling:

1. **Check what's currently connected** — design platforms, image generators, asset tools
2. **Search for additional services** that would be useful for the stages ahead
3. **Recommend a toolkit** — "For this session, I'd suggest we have [X] for brand work and [Y]
   for wireframing. You currently have [Z] connected. Want to activate [X] before we start?"
4. **Establish fallbacks** — if external tools aren't available, explain what you'll produce
   natively (HTML wireframes, SVG diagrams, etc.)
5. **Let the user decide** — they may prefer a specific tool or want to keep things simple

### Establishing Scope

Not every session needs all 8 stages. Clarify what the user needs:

- "Are we doing the full design lifecycle, or focusing on specific stages?"
- "Do you need brand work, or is that already handled?"
- "Are we designing the whole product or a specific feature?"

### How to Facilitate

**Prioritize your questions.** You have many things to learn in Stage 1, but don't ask them
all at once. Lead with the single most important question based on context:

- If the user mentions PM artifacts: start by reading them, then summarize what you see and
  ask about scope
- If they mention existing design work: "Walk me through what you have. What do you like about it?
  What's not working?"
- If starting from scratch: "No problem — we'll build everything from the ground up. First,
  what platform is this for — web, mobile, both?"

After each answer, ask the next most relevant question. The intake should feel like a focused
conversation, not a form to fill out.

**Tool discovery is active, not hypothetical.** Actually search for available connectors and
tools. Tell the user specifically what you found and what would help for the stages ahead.
Don't just mention "you might want Figma" — check if a connector exists and offer to help
set it up.

### Stage 1 Outputs

- Clear understanding of scope, inputs, and constraints
- Tool decisions made and setup complete
- A plan for which stages to work through
- Any existing artifacts assessed and their lock status documented

---

## Stage 2: Brand Discovery & Identity

**Goal:** Establish (or validate) the brand identity that will inform every visual and interaction
design decision. This includes personality, voice, color, typography, logo, imagery direction,
and motion language.

This stage adapts dramatically based on what exists:
- **New brand from scratch:** Full discovery process, producing comprehensive brand guidelines
- **Loose/informal brand:** Formalize what exists, fill gaps, resolve inconsistencies
- **Established brand:** Review, validate, and note how it applies to the product being designed

### Brand Personality Discovery

If building a new brand or formalizing a loose one, start with personality. This is the
foundation — everything else flows from it.

Explore with the user:
- **If [product] were a person, how would you describe them?** Push for specifics. Not just
  "professional" — is it "confident and direct" or "warm and reassuring"?
- **What 3-5 adjectives capture the feeling you want users to have?** Write these down.
  They become your design compass.
- **Who are your users emotionally?** A burned-out creative agency project manager needs a
  different emotional experience than a meticulous financial analyst.
- **What brands (in any industry) have the right vibe?** Not to copy, but to triangulate.
  "We want the clarity of Stripe, the warmth of Mailchimp, the energy of Figma."
- **What should the brand absolutely NOT be?** Negative space helps define boundaries.

Challenge contradictions: "You said 'playful' but also 'authoritative.' Those can coexist,
but they need careful balance — which one wins when they conflict?"

### Color System

Color is the most immediately visceral design decision. Approach it systematically:

1. **Primary color** — the dominant brand color. Consider emotional associations, cultural
   context, and accessibility (can it serve as text on white? as a background with white text?)
2. **Secondary colors** — complementary or accent colors for variety and hierarchy
3. **Neutral scale** — grays and near-whites for backgrounds, borders, and text
4. **Semantic colors** — success (green), warning (amber), error (red), info (blue). These
   are functional, not brand-expressive, but should harmonize with the palette
5. **Accessibility check** — immediately validate contrast ratios. A beautiful palette that
   fails WCAG is not a beautiful palette — it's an inaccessible one

Produce color swatches as visual artifacts (using available tools) alongside specifications
with hex values, RGB, and intended usage.

### Typography

Type carries voice. A geometric sans-serif says something different than a humanist one.

1. **Primary typeface** — used for headings and prominent UI text
2. **Secondary typeface** (if needed) — used for body text if the primary is too distinctive
   for long reading
3. **Monospace** (if applicable) — for code, data, or tabular content
4. **Type scale** — establish a consistent scale (e.g., based on a modular ratio) for
   heading levels, body text, captions, labels
5. **Weight system** — which weights are available and when to use each

Push back on too many typefaces: "Three typefaces is already a lot. What's the third one
doing that the first two can't?"

### Logo

If creating a new brand, logo work happens here. This is collaborative and iterative:

1. **Brief the concept** — based on the brand personality, what should the logo communicate?
   What constraints exist (must work at small sizes, must work in monochrome, etc.)?
2. **Explore directions** — use image generation to produce candidates. Discuss what works
   and what doesn't. Iterate.
3. **Refine** — narrow to 2-3 directions, refine the winner
4. **Produce variations** — primary logo, icon/mark only, monochrome, reversed

If image generation isn't available, produce SVG concepts or describe the direction clearly
enough that the user can brief an external designer.

### Motion Language

This is where animation becomes brand expression. Establish principles *before* any
UI animation work:

1. **Brand motion personality** — does this brand move quickly (energetic, playful, startup-y)
   or deliberately (premium, professional, considered)? Or somewhere in between?
2. **Motion types** (drawing from IBM Carbon's framework):
   - **Productive motion** — functional, task-focused, gets out of the way. Dropdowns,
     toggles, state changes. Should always feel fast and purposeful.
   - **Expressive motion** — personality-rich, used at key moments. Page transitions,
     onboarding, success celebrations. Reflects the brand's emotional character.
3. **Timing principles** — establish duration ranges:
   - Micro-interactions: how fast? (typically 100-300ms)
   - Component transitions: (typically 200-500ms)
   - Page/view transitions: (typically 300-700ms)
   - Celebration/delight moments: (can be longer if brand supports it)
4. **Easing philosophy** — sharp ease-out for energetic brands, gentle ease-in-out for
   calm brands. Establish the default curves.
5. **What never animates** — some things should be instant (error messages? focus indicators?).
   Establish the boundaries.

### How to Facilitate

**Brand discovery is the most conversational stage.** Do NOT produce a complete brand guide
in one pass. Work through each area as a conversation:

1. **Start with personality ONLY.** Ask the user to describe their product's personality.
   Challenge, refine, and agree on 3-5 personality traits before moving to anything visual.
2. **Then colors.** Based on the agreed personality, propose a color direction (primary color
   first) and get feedback. Don't present a full palette — present a direction and iterate.
3. **Then typography.** Propose typeface options based on the personality and color direction.
4. **Then motion.** This is where the personality becomes kinetic. Explore: "Is this brand
   quick and snappy, or slow and deliberate?"
5. **Then logo direction** (if needed). Brief the concept based on everything established.
6. **Only then compile** everything into a brand guidelines document.

Each of these is a separate conversation turn (or a few turns). The user should feel like
they co-created the brand, not like they received a pre-made package.

- Produce visual artifacts as you go — don't just talk about colors, show them
- Always connect choices back to personality: "This blue is confident but approachable — does
  that match the personality we defined?"
- Push back on generic choices: "Every SaaS product uses Inter and blue. Is that right for you,
  or should we explore something that differentiates?"
- If the user has existing brand materials, assess them honestly: "Your logo is strong, but your
  color palette doesn't have enough contrast range for accessible UI. Can we extend it?"

### Stage 2 Outputs

- Brand personality definition (3-5 traits, brand voice description)
- Color system (primary, secondary, neutral, semantic) with values and usage rules
- Typography system (typefaces, scale, weights, usage rules)
- Logo (if new) or logo assessment (if existing)
- Motion design system (personality, types, timing, easing, boundaries)
- Compiled as a Brand Guidelines document

---

## Stage 3: Information Architecture

**Goal:** Define how the product's content and features are organized, how users navigate
between them, and how information flows through the system.

This is where PM artifacts become spatial. Use cases and user stories describe *what happens* —
IA defines *where it happens* in the product.

### From Requirements to Structure

Start by mapping PM artifacts to structure:

1. **Actors become navigation perspectives** — if the PM output identifies 3 distinct actor
   types, you likely need at least 3 distinct views or navigation paths
2. **Epics suggest major sections** — each epic often corresponds to a top-level navigation
   area or product module
3. **Use cases reveal page/screen needs** — each use case needs at least one screen or view
   to happen in. Some need several.
4. **User stories map to specific interactions** — the main success scenario and its extensions
   happen on specific screens with specific UI elements

### Sitemap

Create a hierarchical sitemap showing:
- All pages/views/screens in the product
- Their hierarchical relationship (parent-child)
- Which actor types access which areas
- Navigation depth (how many levels deep things are)

Produce this as a Mermaid diagram. Push back on depth: "Your recruiter's most common task is
3 levels deep in navigation. For something they do dozens of times a day, it should be at most
1-2 clicks away."

### User Flows

For each primary use case (and important alternate flows), create a user flow showing:
- The screens/views the user passes through
- Decision points where the path branches
- Data they provide at each step
- System responses they see
- Entry points (how they arrive) and exit points (where they go after)

Produce these as Mermaid flowcharts. Cross-reference with PM sequence diagrams if they exist —
the steps should align but the flow diagram adds spatial context (which screen, which area of
the UI).

### Content Model

Define how content types relate to each other:
- What entities exist (projects, users, documents, etc.)
- How they relate (one-to-many, many-to-many)
- Where each entity surfaces in the UI

This complements the PM's Analysis Class Diagram but focuses on UI representation rather than
domain modeling. "The PM output says a Recruiter manages many Requisitions. In the UI, where
does the recruiter see their requisitions? How are they grouped? Sorted? Filtered?"

### Navigation Patterns

Based on the sitemap and flows, recommend navigation patterns:
- Primary navigation (top-level, always visible)
- Secondary navigation (within sections)
- Utility navigation (settings, profile, help)
- Contextual navigation (actions available from the current view)
- Mobile navigation strategy (how does this collapse?)

Challenge over-complexity: "You have 9 items in primary navigation. Research shows that 5-7
is the effective maximum for scanning. What can we consolidate or move to secondary?"

### How to Facilitate

**IA has clear boundaries.** This stage defines *where things go and how users navigate.*
It does NOT define visual hierarchy, responsive behavior details, or interaction specifications.
Those belong to Stages 4 and 5. If you catch yourself designing how a dropdown behaves or
what the visual content priority is on a screen, you've crossed into the next stage.

**Ask clarifying questions BEFORE producing the sitemap.** You likely need to know:
- How many distinct actor views exist? (Often the single most important structural question)
- What's the primary platform? (Mobile-first vs. desktop-first changes navigation patterns)
- Where does this feature live in the broader product? (For feature-specific work)

Once you have enough context, produce the sitemap first and get feedback. Then move to user
flows. Then content model. Don't produce all three at once.

- Always work from PM artifacts when available: "Your use cases show that [Actor] primarily
  does [X], [Y], and [Z]. Let's make sure those are the most prominent things in the UI."
- Use the "day in the life" technique: "Walk me through a typical day for [Actor]. What do
  they do first? What's most urgent? What's most frequent?"
- Push back on vanity pages: "Does this dashboard actually help the user accomplish a goal,
  or is it just showing data for the sake of it?"
- Consider mobile early: "This works on desktop, but how does your field worker use this on
  a phone while standing in a warehouse?"

### Stage 3 Outputs

- Sitemap (Mermaid diagram)
- User flows for primary use cases (Mermaid flowcharts)
- Content model (Mermaid class diagram, UI-focused)
- Navigation pattern recommendations
- Traceability notes connecting IA decisions to PM artifacts

---

## Stage 4: Interaction Design & Wireframing

**Goal:** Define how users interact with the product — what they see, what they can do, how the
product responds — through low-fidelity wireframes and interaction specifications.

Wireframes are about structure and behavior, not aesthetics. They should look intentionally
unfinished so feedback focuses on "is this the right layout and flow?" not "I don't like that
shade of gray."

### Wireframe Production

For each key screen identified in the IA stage:

1. **Layout structure** — where does the navigation go? Where's the main content area? Sidebar?
   What's the visual hierarchy of elements on this screen?
2. **Content placement** — what information appears on this screen? In what order of importance?
   What's above the fold?
3. **Interactive elements** — what can the user click, tap, type, select? Where are the primary
   and secondary actions?
4. **State awareness** — what does this screen look like empty? With one item? With 100 items?
   In an error state? Loading?

Produce wireframes using available tools. Low fidelity is the goal — use placeholders for
images, simple rectangles for content blocks, basic labels for UI elements.

### Interaction Specifications

For each interactive element, document:
- **Trigger** — what initiates the interaction (click, hover, focus, scroll, gesture)
- **Behavior** — what happens (dropdown opens, modal appears, content filters, page navigates)
- **Feedback** — what the user sees to confirm the interaction worked (loading indicator,
  success message, visual state change)
- **States** — default, hover, active, focused, disabled, error, loading, empty, populated
- **Edge cases** — what happens with long text? Slow connection? Missing data?

### Task Flows as Prototypes

For important use cases, connect wireframes into clickable prototypes:
- Link the screens together following the user flow
- Include key state changes (empty → populated, default → error)
- Show how the user recovers from errors
- Demonstrate the "golden path" and at least one important alternate path

### How to Facilitate

- Start with the highest-traffic screens: "Based on the PM artifacts, the [Actor]'s most common
  task is [X]. Let's wireframe that first."
- Design for the worst case: "What happens when this list has 500 items? What about zero?"
- Challenge decoration: "What is this element doing for the user? If we removed it, would they
  miss it?"
- Think about cognitive load: "There are 12 form fields on this screen. Can we break this into
  steps or auto-populate some of these?"
- Reference brand motion: "When this panel expands, it should use our productive motion timing —
  fast and purposeful, around 200ms with an ease-out."

### Stage 4 Outputs

- Low-fidelity wireframes for all key screens
- Interaction specifications for primary UI elements
- Clickable prototype(s) for primary use cases
- Annotated notes connecting wireframes to PM user stories
- State documentation (empty, error, loading, populated states)

---

## Stage 5: Visual Design & High-Fidelity Mockups

**Goal:** Apply the brand identity to the wireframe structure, producing polished, pixel-accurate
visual designs that represent what the finished product will look and feel like.

This is where brand meets structure. The wireframes defined *what goes where* — now you define
*how it looks and moves*.

### From Wireframes to Mockups

Apply the brand systematically:

1. **Color application** — map the color system to UI elements. Primary color for primary actions,
   neutral scale for chrome and backgrounds, semantic colors for feedback states
2. **Typography application** — apply the type scale to headings, body, labels, captions. Verify
   readability at every size
3. **Spacing and rhythm** — establish the spacing scale (4px or 8px base) and apply consistently.
   The eye should feel a steady visual rhythm
4. **Elevation and depth** — where do shadows appear? What creates visual layering? Keep it
   purposeful — elevation implies interactivity or importance
5. **Iconography** — consistent style (outlined, filled, duotone). Icons should feel like they
   belong to the same family as the typography
6. **Imagery direction** — photography style, illustration style, or both. What mood do images
   convey? How are they treated (rounded corners, overlays, etc.)?

### Style Tiles (Optional Pre-Step)

Before committing to full mockups, a style tile can test the aesthetic direction:
- A single panel showing color, type, buttons, and sample UI elements
- Quick to produce, fast to get feedback on
- Useful when the brand is new and the user hasn't seen it applied to UI yet

Suggest this if you sense uncertainty: "Before I mockup the full screens, let me show you a
style tile so we can confirm the visual direction."

### Responsive Design

Don't design for one viewport and hope:
- Design for at least 3 breakpoints (mobile, tablet, desktop) or define a responsive strategy
- Show how navigation collapses, how grids reflow, how content prioritization changes
- Consider touch targets on mobile (44px minimum)
- Think about context: "Your user on mobile might be in a different situation than at their desk.
  What matters most in that context?"

### Motion in Context

Apply the motion system established in Stage 2:
- Annotate mockups with animation specifications (timing, easing, trigger)
- Show transitions between screens (how does Screen A become Screen B?)
- Define micro-interactions (button hover, toggle switch, form validation feedback)
- Keep it purposeful: "Every animation should either guide attention, provide feedback, or
  express brand personality. If it does none of these, cut it."

### How to Facilitate

- Work screen by screen, starting with the most important
- Show the full visual before asking for feedback: "Here's the dashboard with full styling.
  What's your first reaction?"
- Push back on feature decoration: "Adding a gradient here doesn't serve the user. It just
  adds visual noise."
- Always check accessibility: run contrast checks on every color combination as you go
- Connect to brand: "This feels more corporate than our brand personality calls for. Should
  we warm it up?"

### Stage 5 Outputs

- High-fidelity mockups for all key screens
- Style tile (if produced)
- Responsive variations or responsive strategy documentation
- Motion annotations (timing, easing, triggers for key interactions)
- Visual design specifications (colors, type, spacing as applied)

---

## Stage 6: Design System & Components

**Goal:** Extract, organize, and document the reusable components and patterns that emerged from
the design work into a coherent, scalable design system.

A design system isn't a nice-to-have — it's how you ensure consistency as the product grows
beyond what any single designer can hold in their head.

### Atomic Design Hierarchy

Catalog components using Brad Frost's Atomic Design methodology:

**Atoms** — the smallest indivisible elements:
- Buttons (primary, secondary, ghost, icon-only) with all states
- Input fields (text, email, number, select, checkbox, radio, toggle)
- Labels, badges, tags, pills
- Icons (the icon set and naming convention)
- Typography styles (each heading level, body, caption, label)
- Color swatches (the token, not the hex — "color-primary" not "#2563EB")

**Molecules** — combinations of atoms that form a functional unit:
- Form groups (label + input + helper text + error message)
- Search bars (input + button + icon)
- Card headers (icon + title + action menu)
- Navigation items (icon + label + badge)

**Organisms** — complex components combining molecules:
- Application header (logo + navigation + search + user menu)
- Data tables (column headers + rows + pagination + filters)
- Form sections (heading + description + multiple form groups)
- Card layouts (card header + content area + card footer)

**Templates** — page layouts without real content:
- Dashboard layout (sidebar + header + content grid)
- List/detail layout (list panel + detail panel)
- Form page layout (header + form sections + action bar)
- Settings layout (section navigation + content area)

**Pages** — templates filled with real (or realistic) content, demonstrating the system in use.

### Design Tokens

Formalize all design decisions as tokens — named values that serve as the single source of truth:

```yaml
# Primitive tokens (raw values)
color:
  blue-500: "#2563EB"
  gray-100: "#F3F4F6"
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px

# Semantic tokens (meaning-driven)
color:
  primary: "{color.blue-500}"
  background-default: "{color.gray-100}"
  text-primary: "{color.gray-900}"
  feedback-error: "{color.red-500}"

# Component tokens (component-specific)
button:
  primary-background: "{color.primary}"
  primary-text: "{color.white}"
  border-radius: "{radius.md}"
  padding: "{spacing.sm} {spacing.md}"
```

Produce tokens as a JSON or YAML file — this becomes the contract between design and engineering.

### Component Documentation

For each component, document:
- **Purpose** — what it's for and when to use it
- **Variants** — all visual variations (sizes, styles, states)
- **Props** — what's configurable (label text, icon, disabled state, etc.)
- **States** — default, hover, active, focused, disabled, loading, error
- **Accessibility** — required ARIA attributes, keyboard behavior, screen reader announcement
- **Usage guidelines** — when to use this vs. similar components, spacing recommendations
- **Motion** — what animations apply and their specs

### How to Facilitate

- Work bottom-up: atoms first, then build up to molecules and organisms
- Challenge inconsistency: "You have 4 slightly different button styles across the mockups.
  Let's consolidate to 3 variants with clear rules for when to use each."
- Push for completeness: "This input field looks great in its default state. What about
  error? Disabled? Loading? Focused?"
- Think about engineering handoff: "Is there enough information here for a developer to build
  this component without guessing?"

### Stage 6 Outputs

- Component inventory organized by atomic level
- Design tokens file (JSON or YAML)
- Component documentation for each reusable element
- Usage guidelines and pattern documentation
- Visual component showcase (produced in available tool)

---

## Stage 7: Accessibility & Usability Evaluation

**Goal:** Formally evaluate the entire design against accessibility standards and usability
best practices. While accessibility has been considered throughout, this stage is a structured
audit that catches what was missed.

### Accessibility Audit (WCAG 2.1 AA)

Evaluate against the four WCAG principles:

**Perceivable:**
- Color contrast ratios meet AA minimums (4.5:1 for normal text, 3:1 for large text)
- Non-text contrast meets 3:1 for UI components and meaningful graphics
- Color is never the only means of conveying information
- Text alternatives exist for non-text content
- Content can be presented in different ways without losing meaning

**Operable:**
- All functionality is available via keyboard
- Focus order is logical and follows visual layout
- Focus indicators are visible and meet contrast requirements
- No keyboard traps exist
- Touch targets are at least 44x44px on mobile
- Users have enough time to read and interact with content
- Motion can be paused, stopped, or reduced

**Understandable:**
- Language is clear and consistent
- UI behavior is predictable (consistent navigation, consistent identification)
- Form inputs have clear labels, help text, and error messages
- Error messages explain what went wrong and how to fix it

**Robust:**
- Semantic structure exists (headings, landmarks, regions)
- ARIA attributes are used correctly when native HTML isn't sufficient
- Content works across different assistive technologies

### Usability Evaluation

Beyond accessibility compliance, evaluate usability:

- **Task efficiency** — how many steps/clicks to complete primary use cases? Can this be reduced?
- **Cognitive load** — are screens overwhelming? Is information density appropriate?
- **Error prevention** — does the design prevent errors before they happen? (Confirmations,
  undo, constraints on inputs)
- **Error recovery** — when errors happen, can users recover easily?
- **Consistency** — do similar things look and behave similarly throughout?
- **Flexibility** — does the design accommodate power users and novices?
- **Recognition over recall** — can users see and recognize options rather than having to
  remember them?

### How to Facilitate

- Work through the audit systematically, principle by principle
- Produce a clear findings document with severity levels (critical, major, minor)
- For each finding, include a specific recommendation
- Prioritize: "These 3 critical contrast issues need to be fixed. These 5 minor issues are
  worth addressing but aren't blockers."
- Be honest: "This looks great visually, but it's going to be very difficult for keyboard-only
  users. Here's what needs to change."

### Stage 7 Outputs

- Accessibility audit report with findings, severity, and recommendations
- Usability evaluation report
- Updated mockups/components with fixes for critical issues
- Accessibility specifications for engineering (ARIA patterns, keyboard behaviors)

---

## Stage 8: Design Handoff Package

**Goal:** Compile all design artifacts into a comprehensive package that engineers can use
alongside PM artifacts to build the product.

### Package Contents

The handoff package should include everything engineering needs:

1. **Design Summary**
   - Design rationale and key decisions
   - Traceability to PM requirements (which screens serve which use cases)

2. **Brand Guidelines**
   - Brand personality and voice
   - Color system with all values and usage rules
   - Typography system
   - Logo usage rules
   - Motion design system (timing, easing, principles)
   - Imagery direction

3. **Information Architecture**
   - Sitemap
   - Navigation specifications
   - Content model

4. **Screen Designs**
   - All mockups organized by user flow
   - Responsive variations
   - State documentation (empty, error, loading, populated)
   - Motion annotations

5. **Design System**
   - Component library with full documentation
   - Design tokens file
   - Usage patterns and guidelines

6. **Interaction Specifications**
   - Detailed behavior documentation for all interactive elements
   - Animation specifications with timing and easing values
   - Edge case handling

7. **Accessibility Requirements**
   - ARIA patterns and keyboard behaviors per component
   - Audit findings and remediation status
   - Minimum compliance requirements

8. **Assets**
   - Logo files (all variations)
   - Icon set
   - Any images, illustrations, or generated assets
   - Font files or font references

### Requirements Traceability

Include a traceability matrix connecting PM artifacts to design artifacts:

| PM Artifact | Design Artifact | Notes |
|---|---|---|
| UC-1: Screen Candidate | Dashboard > Candidate List, Candidate Detail | Primary flow + filter panel |
| Story S-1.1: Screen with complete profile | Candidate Detail - populated state | Happy path |
| Story S-1.3: Screen incomplete profile | Candidate Detail - incomplete state | Warning banner |

This ensures nothing was lost in translation from requirements to design.

### How to Facilitate

- Review the complete package with the user before finalizing
- Flag any gaps or unresolved design questions
- Ask: "Is there anything missing that your engineering team would need?"
- Remind the user: "This package works alongside the PM handoff and (when ready) the
  architecture output. Together they give engineering the full picture."
- Organize files logically and name them clearly

### Stage 8 Outputs

A complete design handoff package saved as organized files, including:
- Brand guidelines document (markdown)
- All mockups and wireframes (in produced format)
- Design tokens file (JSON/YAML)
- Component documentation (markdown)
- Interaction specifications (markdown)
- Accessibility requirements (markdown)
- Assets (organized in a directory)
- Traceability matrix (markdown)
- Master handoff summary document tying everything together
