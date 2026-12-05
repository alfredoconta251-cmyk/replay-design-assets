# REPLAY Design

**Design direction for a calm, premium personal game library for macOS.**

REPLAY should feel familiar at first glance and distinctive in execution. It combines the clarity of Apple Music, the structure of Finder and the restrained material language of macOS without copying an Apple application literally.

![Current REPLAY interface](replay-apple-design/assets/replay-current-ui.png)

## Product principle

The game library is the product.

Every surface, control and motion should help people discover, organize and open their games with confidence. Navigation and tools support the collection; they never compete with the covers or become the visual identity.

## Visual north star

> Personal, precise, quiet and content-first.

| Principle | REPLAY expression |
|---|---|
| Clarity | Strong hierarchy, clear labels and predictable states |
| Deference | Neutral surfaces let game artwork remain dominant |
| Precision | Consistent alignment, spacing, typography and control sizes |
| Familiarity | macOS-inspired behavior, grouping and interaction patterns |
| Identity | A restrained palette and editorial treatment unique to REPLAY |

## Core references

- **Apple Music:** library organization, cover-led hierarchy and metadata
- **Finder:** sidebar structure, list density and multi-selection
- **System Settings:** calm surfaces, settings grouping and control proportion
- **macOS:** desktop behavior, window resizing, toolbars and native expectations

These references inform the quality bar. They are not templates to replicate.

## Design at a glance

### Keep clear

- Main library and collection views
- Game covers and artwork
- Titles, metadata and personal notes
- Permanent content panels

### Use Liquid Glass sparingly

Liquid Glass belongs to functional navigation and transient controls, such as a toolbar, sidebar, menu or popover. It should not be applied to every card, used as decoration or allowed to reduce text legibility.

CSS blur can approximate the effect on the web. It is not native Liquid Glass.

### Maintain identity

- Neutral surfaces by default
- Blue only for selection, focus and meaningful action
- Compact controls instead of oversized CTAs
- Deliberate whitespace instead of decorative containers
- Consistent cover ratios and grid spacing

## Documentation

- [Read the complete design guide](replay-apple-design/replay-apple-design.md)
- [Review the design guardrails](replay-apple-design/AGENTS.md)

The complete guide covers visual direction, typography, layout, components, interaction states, Liquid Glass, implementation tokens, accessibility and visual QA.

## Working assets

| Asset | Purpose |
|---|---|
| [Replay current UI](replay-apple-design/assets/replay-current-ui.png) | Interface state to refine |
| [Replay concept](replay-apple-design/assets/replay-concept.png) | Composition and hierarchy reference |

## Quality bar

Before a design is considered complete:

- [ ] The library remains the primary visual focus
- [ ] Typography, spacing and alignment feel deliberate
- [ ] Controls are compact and consistent
- [ ] Light and dark appearances have equivalent clarity
- [ ] Focus, hover, selected, disabled and empty states are designed
- [ ] Keyboard navigation and contrast are verified
- [ ] Liquid Glass is used only when it has a functional purpose
- [ ] Changes are compared visually at approved viewport sizes
