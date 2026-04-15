# Project overview
This repository builds a static website using HTML and CSS only.

---

## Core principles
- Reuse components and tokens as much as possible.
- Prefer system-level styling over page-specific one-off styles.
- Build desktop-first. Mobile responsiveness is a later phase unless explicitly requested.
- Keep HTML semantic and CSS structured.
- Do not add JavaScript unless explicitly requested.
- Do not add frameworks, preprocessors, or libraries unless explicitly requested.

---

## Design system rules
Treat these as canonical building blocks:

- Root tokens
- Layout primitives (container, stack, cluster, grid)
- Section patterns
- Cards
- Buttons
- Icons
- Placeholders
- Typography roles

Before creating new CSS:
1. Check if an existing token can be used
2. Check if an existing utility can solve it
3. Check if an existing component can be reused
4. Only then create something new

---

## Token system
All design values must come from `:root` custom properties where practical.

Use tokens for:
- colors (raw palette + semantic aliases)
- spacing
- radius
- shadows
- border widths
- layout widths
- typography sizes
- line heights
- transitions
- z-index

Avoid hardcoded values inside components.

Prefer:
- semantic tokens (e.g. `--color-text`, `--color-surface`)
over
- raw palette usage in components

---

## CSS architecture
Organize CSS in layers:

1. tokens
2. base / reset
3. layout primitives
4. utilities
5. components
6. sections
7. page-specific overrides (last resort)

Page-specific styling should be minimal.

---

## Section system (CRITICAL)

The website is structured as:

Page → Section → Subsection → Item

Rules:
- DO NOT flatten nested structures
- Preserve grouping relationships
- Sections represent major vertical blocks
- Subsections represent grouped content within a section
- Items are repeated units (cards, list entries, etc.)

### Section expectations
- Use a consistent `.section` base
- Use modifiers or composition, not one-off section classes
- Sections control spacing, layout, and background
- Sections should be reusable across pages

### Subsection expectations
- Represent grouped content within a section
- Should not behave like full sections
- Should reuse layout primitives (grid, stack, etc.)

### Items
- Use components (cards, list items, etc.)
- Avoid custom styling per item group

---

## Layout primitives
Prefer composition over custom layouts.

Use and reuse:
- `.container`
- `.stack` (vertical spacing)
- `.cluster` (horizontal grouping)
- `.grid` (responsive or fixed grids)
- `.split` (two-column layouts)

Avoid redefining layout rules per section.

---

## Component expectations

### Buttons
- Use `.btn` base + modifiers (`.btn-primary`, `.btn-secondary`, etc.)
- Do not create new button classes unless necessary

### Cards
- Use a single `.card` base
- Extend with modifiers, not new components

### Grid
- Use shared grid utilities
- Do not define per-section grids unless unavoidable

### Icons
- Must follow consistent sizing and alignment
- Should not break layout flow

### Placeholders
- Use shared placeholder styles
- Avoid custom placeholder implementations per section

---

## HTML rules
- Use semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`
- Reflect hierarchy in structure (nested sections/subsections)
- Avoid excessive wrapper divs
- Avoid IDs for styling
- Prefer class-based reusable patterns

---

## Desktop-first workflow
- Design and implement for desktop first
- Establish consistent spacing and layout rhythm
- Do not optimize for mobile yet

When mobile is introduced:
- adapt layout primitives and tokens
- do NOT rewrite components from scratch

---

## Working style

For any non-trivial task:

1. Inspect existing tokens, components, and layout primitives
2. Identify reusable section or layout patterns
3. Propose a short plan
4. Implement using maximum reuse
5. Avoid introducing one-off solutions
6. Summarize:
   - what was reused
   - what was newly created
   - what should be refactored later

---

## What to avoid
- One-off classes for each section
- Duplicated components with small differences
- Hardcoded spacing or colors
- Page-specific layout logic
- Flattening nested content structures
- Creating new abstractions before reuse is attempted
- Premature mobile-specific complexity

---

## Done means
A task is complete when:

- HTML and CSS work correctly
- Tokens are used instead of hardcoded values
- Components and layout primitives are reused
- Section hierarchy is preserved
- Layout is consistent across pages
- No obvious duplication exists
- Summary clearly explains reuse and new abstractions