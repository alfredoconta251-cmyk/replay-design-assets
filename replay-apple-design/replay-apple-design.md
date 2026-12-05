# REPLAY — Design Guide

> **Purpose:** define the visual and interaction direction for REPLAY, a premium personal game library for the desktop web.
>
> **Status:** design specification
> **Last reviewed:** 5 December 2026
> **Primary platform:** modern desktop browsers

---

## 1. Intent

REPLAY should feel as calm and intentional as a personal media library, not as a gaming launcher or a SaaS dashboard.

The experience combines:

- **macOS Tahoe:** navigation, materials, depth and desktop-window behavior
- **Apple Music:** collection organization, cover-led hierarchy and metadata
- **Finder:** sidebar structure, density and predictable selection
- **System Settings:** restrained controls and clear grouping
- **REPLAY:** a neutral, content-first identity that belongs to the player

The primary hierarchy is fixed:

1. Game artwork
2. Collection and game titles
3. Navigation and tools
4. Decorative and transient surfaces

### The current interface

![Current REPLAY interface](assets/replay-current-ui.png)

The existing interface already establishes a useful structure. Refine hierarchy, surfaces, typography, spacing and states before restructuring the product.

### Concept reference

![REPLAY concept](assets/replay-concept.png)

Use the concept as a reference for composition and visual order. It is not a literal target or a reason to add more visual effects.

---

## 2. Design principles

### 2.1 Defer to the collection

Artwork carries most of the emotional weight. Keep backgrounds quiet and avoid ornament that competes with a cover.

### 2.2 Make hierarchy inevitable

A user should understand where they are, what is selected and what can be acted on without scanning for labels or decoration.

### 2.3 Use familiar desktop behavior

Preserve stable navigation, predictable selection, conventional menus and clear keyboard focus. Do not simulate macOS window chrome inside a browser.

### 2.4 Favor precision over personality

Small differences in alignment, spacing and type can have more impact than a visible visual effect. Use the identity to create consistency, not novelty.

### 2.5 Add material only when it explains structure

A glass-like surface may clarify a toolbar or temporary panel. It must not be used because a screen feels empty.

---

## 3. Information architecture

The main library should follow one stable mental model:

| Area | Responsibility |
|---|---|
| Sidebar | Top-level destinations and collections |
| Toolbar | Contextual search and library actions |
| Collection header | Scope, title and primary sorting controls |
| Grid or list | Game discovery and selection |
| Detail view | Metadata, notes and game-specific actions |
| Popovers and menus | Temporary, contextual operations |

Keep navigation names short and descriptive. Avoid nested sidebars, promotional cards and unrelated analytics in the collection view.

---

## 4. Surfaces and materials

### Surface roles

| Surface | Recommended treatment |
|---|---|
| Main canvas | Opaque or minimally textured neutral background |
| Sidebar | Quiet background with clear separation |
| Toolbar | Compact functional control, optionally translucent |
| Game cards | Clear, stable and consistent |
| Popovers and menus | Temporary elevated surfaces |
| Detail panel | Stable content surface with strong contrast |
| Dialog | Scrim plus an intentionally focused elevated panel |

### Liquid Glass

Use Liquid Glass only as a functional layer above content.

**Suitable:**

- Toolbar
- Sidebar
- Menus
- Popovers
- Transient controls over artwork or the library

**Unsuitable:**

- Game covers
- Permanent cards
- Personal notes
- Large panels of primary content
- Decorative backgrounds

CSS blur is an approximation. It does not provide the optical properties of native macOS materials. An opaque fallback is required, and transparency must remain optional for users who prefer reduced transparency.

Avoid:

- Blur on every card
- Decorative borders or glow
- Transparency in every surface
- Large translucent containers
- Reflections that imply native hardware or optical behavior

---

## 5. Color

The palette begins neutral. Blue is an action and state color, not a surface color.

| Token | Light | Dark |
|---|---|---|
| `--replay-background` | `#F5F5F7` | `#1C1C1E` |
| `--replay-sidebar` | `#EAEAED` | `#202124` |
| `--replay-surface` | `#FFFFFF` | `#252527` |
| `--replay-surface-secondary` | `#F0F0F2` | `#303033` |
| `--replay-text-primary` | `#1D1D1F` | `#F5F5F7` |
| `--replay-text-secondary` | `#6E6E73` | `#A1A1A6` |
| `--replay-separator` | `#D8D8DC` | `#414145` |
| `--replay-accent` | `#007AFF` | `#0A84FF` |

These values are proposed REPLAY tokens, not Apple brand values.

### Color rules

- Reserve blue for selection, focus and primary action
- Use neutral text for metadata and secondary copy
- Keep destructive actions red only in context
- Avoid neon, purple, gold, glow and decorative gradients
- Do not make every dark surface pure black
- Test normal, hover, pressed, selected, disabled and focus states

---

## 6. Typography

Use the native system font stack as the primary implementation.

```css
font-family:
  -apple-system,
  BlinkMacSystemFont,
  "Segoe UI",
  Helvetica,
  Arial,
  sans-serif;
```

### Type scale

| Role | Light role | Suggested size |
|---|---|---|
| Collection title | Large title | 28–32 px |
| Section title | Title 2/3 | 20–22 px |
| Game title | Headline | 14–16 px |
| Body | Body | 14–15 px |
| Metadata | Secondary | 12–13 px |
| Control | Control text | 13–14 px |

The scale may use fewer levels in implementation. Never create a new size for a one-off heading.

### Typography rules

- Prefer regular and semibold weights
- Use sentence case
- Avoid large amounts of bold text
- Keep line-height consistent within each text role
- Do not rely on small text and low contrast for hierarchy
- Truncate metadata only after preserving at least the game title

---

## 7. Layout and spacing

Use a small, predictable spacing scale.

```css
--replay-space-1: 4px;
--replay-space-2: 8px;
--replay-space-3: 12px;
--replay-space-4: 16px;
--replay-space-5: 20px;
--replay-space-6: 24px;
--replay-space-8: 32px;
```

### Layout rules

- Let spacing establish groups before adding a border
- Align sidebar labels, toolbar controls, headers and grid starts
- Keep cover ratios consistent inside a view
- Use a defined grid, not a collection of individual widths
- Preserve comfortable density in desktop windows
- Keep controls compact and grouped by purpose
- Avoid turning every section into a rounded card
- Use separators only where they improve orientation

---

## 8. Components

### Sidebar

- One clear selected state
- Small, familiar icons or compact text, never both by default
- Stable destinations above collections
- Collection names may truncate with a tooltip or accessible label
- Use separators sparingly

### Toolbar

- Group search and primary actions logically
- Keep controls visually compact
- Make current sorting and filtering state explicit
- Avoid a toolbar that becomes taller than the content hierarchy

### Search

- Search should feel immediate and predictable
- Preserve the query and provide a clear reset action
- Show useful empty states instead of a blank grid
- Support keyboard focus and Escape behavior

### Game card

- Artwork is the dominant element
- Preserve consistent cover ratios
- Keep title and one or two relevant metadata lines close to the cover
- Selection should be visible without obscuring the artwork
- Do not apply blur, transparency or decorative shadows to every card

### Detail view

- Begin with the cover and identity of the game
- Group technical metadata into scannable sections
- Keep notes and personal information quiet but readable
- Make primary action clear and secondary actions compact

### Menus and popovers

- Prefer native or native-like behavior
- Use stable ordering and familiar separators
- Keep rows compact
- Avoid nested popovers where a side panel or dialog is clearer

---

## 9. Interaction and motion

### Selection

- Selection must be visible in text, shape and state, not by color alone
- Show focus independently from selection
- Never rely on a hover state to expose essential controls

### Motion

- Use motion to show position or relationship
- Keep common transitions near 150–200 ms
- Prefer opacity and transform over layout-heavy animation
- Respect `prefers-reduced-motion`
- Do not animate scroll position or content solely for decoration

### Keyboard

Prioritize:

- Search shortcut
- Sidebar navigation
- Grid navigation
- Open and close detail views
- Clear selection
- Menus and popovers
- Visible two-state focus

Keyboard focus must never depend on mouse hover.

---

## 10. States

Every component should define:

| State | Requirement |
|---|---|
| Default | Stable and discoverable |
| Hover | Clear but restrained |
| Pressed | Immediate and physical |
| Selected | Distinct in shape and/or icon, plus color |
| Focus | Visible contrast and predictable outline |
| Disabled | Legible enough to understand, clearly unavailable |
| Loading | Stable layout and minimal motion |
| Empty | Explain what to do next |
| Error | Identify the issue and provide recovery |

Empty collections and search results are part of the product, not edge cases.

---

## 11. Liquid Glass on the web

Example of a restrained, fallback-safe material:

```css
.replay-glass {
  background: rgba(248, 248, 250, 0.76);
  -webkit-backdrop-filter: blur(20px) saturate(160%);
  backdrop-filter: blur(20px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.48);
  box-shadow:
    0 1px 2px rgba(0, 0, 0, 0.04),
    0 8px 24px rgba(0, 0, 0, 0.06);
}

@media (prefers-color-scheme: dark) {
  .replay-glass {
    background: rgba(37, 37, 40, 0.78);
    border-color: rgba(255, 255, 255, 0.09);
  }
}

@supports not (backdrop-filter: blur(1px)) {
  .replay-glass {
    background: #F1F1F3;
  }
}

@media (prefers-reduced-transparency: reduce) {
  .replay-glass {
    background: #F1F1F3;
  }
}

@media (prefers-color-scheme: dark) and
       (prefers-reduced-transparency: reduce) {
  .replay-glass {
    background: #252527;
  }
}

@media (prefers-reduced-motion: reduce) {
  .replay-glass,
  .replay-glass * {
    transition-duration: 0.01ms !important;
  }
}
```

Prefer an app setting for reducing transparency where possible. Do not rely only on CSS support detection or a browser-specific media query.

---

## 12. Accessibility

Accessibility is part of the visual system, not a final audit.

Required checks:

- Text contrast in light and dark appearances
- Visible keyboard focus
- Accessible names for icon-only controls
- Semantic headings and landmarks
- Keyboard-operable menus and dialogs
- Trapping and restoring focus for modal surfaces
- Reduced motion
- Reduced transparency
- Zoom and enlarged text
- Stable layouts with long localized strings

Automated tools identify defects; they do not replace manual review.

---

## 13. Implementation rules

- Inspect existing code before changing components
- Reuse components and dependencies when they are appropriate
- Centralize color, spacing, radius, shadow and material tokens
- Support light and dark appearances
- Keep tokens semantic, not component-specific
- Preserve existing behavior while refining appearance
- Do not add dependencies without a concrete use
- Never fake a native window chrome inside the browser
- Integrate native window behavior only when the app is actually packaged

---

## 14. Visual QA

Approval requires rendered UI, not source inspection.

Test:

1. 1440 × 900 desktop viewport
2. A narrower desktop viewport
3. Window and sidebar resizing
4. Light appearance
5. Dark appearance
6. Empty, loading and error states
7. Hover, pressed, selected, disabled and focus states
8. Keyboard navigation
9. Long titles and localized copy
10. Reduced motion and reduced transparency

Capture screenshots in the same browser, environment and scale. Compare against approved baselines. Fix visual regressions and repeat the review.

---

## 15. Recommended workflow

1. Audit the existing interface
2. Establish semantic design tokens
3. Refine the sidebar and toolbar
4. Improve search and collection controls
5. Standardize game cards and detail views
6. Apply Liquid Glass only to functional surfaces
7. Add or verify interaction states
8. Run accessibility checks
9. Capture and compare visual baselines
10. Complete the polish pass

### Acceptance checklist

- [ ] Library artwork remains visually dominant
- [ ] Sidebar and toolbar are quiet and structurally clear
- [ ] Blue is used only for meaningful action or state
- [ ] Cards and detail surfaces remain stable
- [ ] Liquid Glass has a clear functional role
- [ ] Light and dark appearances feel equally designed
- [ ] Keyboard focus and selection are unambiguous
- [ ] Empty and loading states preserve layout
- [ ] The layout adapts predictably to resizing
- [ ] Contrast and text legibility are verified
- [ ] Screenshots are compared to approved baselines

---

## 16. Reference sources

### Apple primary sources

- [Apple — macOS and macOS Tahoe](https://www.apple.com/macos/)
- [Apple Developer — Design Resources](https://developer.apple.com/design/resources/)
- [Human Interface Guidelines — Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos/)
- [Human Interface Guidelines — Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
- [Human Interface Guidelines — Materials](https://developer.apple.com/design/human-interface-guidelines/materials)
- [Human Interface Guidelines — Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)
- [Human Interface Guidelines — Color](https://developer.apple.com/design/human-interface-guidelines/color)
- [Human Interface Guidelines — Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
- [Human Interface Guidelines — SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)
- [WWDC25 — Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/)

### Implementation and QA

- [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots)
- [Playwright accessibility testing](https://playwright.dev/docs/accessibility-testing)
- [axe-core](https://github.com/dequelabs/axe-core)
- [Anthropic frontend-design skill](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design)
- [Vercel agent skills](https://github.com/vercel-labs/agent-skills)
- [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines)

---

## Final direction

Use Apple Music for library organization, macOS for navigation and desktop behavior, and the HIG for visual and interaction discipline. REPLAY earns its identity through restraint, precision and a clear priority: the games remain the center of the experience.
