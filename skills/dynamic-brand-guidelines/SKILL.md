---
name: dynamic-brand-guidelines
description: Applies project-specific brand colors, typography, and design patterns to any artifact by reading from /brandguidelines/design.json. Use when brand colors, style guidelines, visual formatting, or design standards apply. Works with any project's design system.
license: MIT
---

# Dynamic Brand Styling

## Overview

To access a project's official brand identity and style resources, use this skill.

**MANDATORY FIRST STEP**: Before ANY frontend design, styling, or UI work, you MUST:

1. Read the project's brand configuration file at `/brandguidelines/design.json`
2. Parse and internalize all design tokens, variables, and guidelines
3. Apply these values consistently throughout all design decisions

This skill dynamically loads brand guidelines from the project's `/brandguidelines/design.json` file, enabling consistent brand application across any project without hardcoded values.

**Keywords**: branding, corporate identity, visual identity, post-processing, styling, brand colors, typography, visual formatting, visual design, design system, design tokens, UI theming

## Fallback Behavior

### If design.json Does Not Exist

STOP and inform the user:

> "No brand guidelines found at `/brandguidelines/design.json`. Would you like me to create a design.json template for your project? This file defines your brand's colors, typography, spacing, components, animations, and visual identity."

Do NOT proceed with generic defaults. Wait for user confirmation to create the template or provide their own brand guidelines.

### If design.json Is Incomplete

**Missing Required Sections** (colorSystem or typography):
> "Your design.json is missing [section]. This is required for consistent brand application. Please add [section] with the required structure."

**Missing Optional Sections**:
Proceed but note: "Your design.json doesn't define [section]. I'll derive sensible values from your existing brand tokens, but consider adding explicit [section] configuration for more control."

---

## Design Philosophy

### Reading Core Identity

After loading design.json, extract and apply:

1. **designPhilosophy.summary** - The overarching visual narrative
2. **designPhilosophy.coreIdentity** - Array of identity pillars to embody
3. **designPhilosophy.designPrinciples** - Named principles with descriptions guiding all decisions

### Applying Design Principles

Each principle from `designPhilosophy.designPrinciples[]` should inform decisions:

- Read the `name` and `description` of each principle
- Let these guide creative choices when the design.json doesn't specify exact values
- Reference principles when explaining design decisions to users

---

## Brand Guidelines

### Colors

Read color values from `colorSystem` in design.json:

**Background Colors** (from `colorSystem.foundation.background`):
- `primary.value` - Main app background
- `secondary.value` - Card backgrounds, elevated surfaces
- `tertiary.value` - Subtle section differentiation

**Foreground Colors** (from `colorSystem.foundation.foreground`):
- `primary.value` - Headlines, primary text, high emphasis
- `secondary.value` - Supporting text, metadata
- `tertiary.value` - Placeholder text, disabled states

**Accent Colors** (from `colorSystem.accent`):
- `primary.value` and `primary.name` - Primary brand accent for CTAs, badges, active states
- `primaryLight.value` - Tinted backgrounds, subtle accent applications
- `secondary.value` and `secondary.name` - Decorative accents, secondary emphasis

**Border Colors** (from `colorSystem.semantic.border`):
- `subtle` - Light separators
- `medium` - Standard borders
- `strong` - Emphasized borders

**Shadow Color** (from `colorSystem.semantic.shadow`):
- `color` - Base shadow color for elevation

### Color Application Rules

Apply rules from `colorSystem.applicationRules[]` array. Common patterns:
- Avoid pure black for text - use the defined foreground colors
- Reserve primary accent for premium features and primary actions
- Maintain WCAG AA contrast despite any warm/cool palette bias

---

### Typography

Read font configuration from `typography` in design.json:

**Font Families** (from `typography.fontFamilies`):

| Role | Property Path | Purpose |
|------|---------------|---------|
| Display/Headings | `display.family` + `display.fallback` | App name, section headers, hero text |
| Body Text | `body.family` + `body.fallback` | All body text, UI labels, metadata |
| Monospace | `mono.family` + `mono.fallback` | Code, timestamps, quantities |

**Type Scale** (from `typography.scale`):

Each scale entry contains:
- `size` - Font size value
- `lineHeight` - Line height multiplier
- `weight` - Font weight
- `letterSpacing` - Letter spacing (optional)
- `textTransform` - Text transformation (optional)
- `usage` - Guidance on where to apply

Common scale keys: `displayXL`, `displayL`, `displayM`, `headingL`, `headingM`, `body`, `bodySmall`, `caption`, `micro`

**Stylization** (from `typography.stylization`):

Read any special text treatment patterns, such as:
- Date number styling
- App name treatment
- Decorative text effects

---

### Shapes & Spacing

**Border Radius** (from `shapes.borderRadius`):

| Token | Common Values |
|-------|---------------|
| `none` | 0px |
| `sm` | 8px |
| `md` | 12px |
| `lg` | 16px |
| `xl` | 20px |
| `full` | 9999px (pills) |

**Image Containers** (from `shapes.imageContainers`):

Read the `rationale` for brand-specific image treatment and apply `sizes` for different contexts (hero, grid, list, thumbnail).

**Containers** (from `shapes.containers`):

Component-specific shape treatments for featured images, cards, buttons, etc.

**Shadows** (from `shadows`):

| Level | Usage |
|-------|-------|
| `none` | No elevation |
| `subtle` | Buttons, minimal elevation |
| `soft` | Cards, content containers |
| `medium` | Navigation, tab bars |
| `elevated` | Modals, overlays |

Reference `shadows.usage` for component-specific shadow application.

**Spacing Scale** (from `spacing.scale`):

Standard spacing tokens (xxs, xs, sm, md, lg, xl, xxl, xxxl, huge) with pixel values.

**Layout Spacing** (from `spacing.layout`):
- `screenPadding` - App-wide padding
- `sectionSpacing` - Between major sections
- `cardPadding` - Internal card padding
- `listItemPadding` - List item padding
- `componentGap` - Gap between sibling components

**Spacing Principles** (from `spacing.principles`):

Apply the array of spacing guidance for consistent whitespace usage.

---

## Components

Read component specifications from `components` in design.json:

### Navigation

**Header** (from `components.navigation.header`):
- Layout, height, background
- App name font and color
- Date/subtitle styling

**Tab Bar** (from `components.navigation.tabBar`):
- Height, background, shadow
- Item count and labels
- Active/inactive colors
- Safe area padding

### Buttons

Read button variants from `components.buttons`:

**Primary**: Filled style with defined background and text color
**Secondary**: Outlined or bordered style
**Ghost**: Text-only, no background
**Icon Button**: Touch target and icon sizing

**States** (from `components.buttons.states`):
- Hover, pressed, disabled treatments

### Badges

Read badge styles from `components.badges`:
- Premium/Pro badges with accent colors
- Filter badges with active/inactive states

### Inputs

Read input field styling from `components.inputs`:
- Text field height, padding, background
- Border styling and focus states
- Placeholder colors

### Cards

Read card variants from `components.recipeCards` or equivalent:
- Featured/hero card layout
- Timeline/grid card layout
- List item card layout

Each card type specifies:
- Image container shape and size
- Content typography
- Action buttons
- Spacing and padding

### Additional Components

Parse any project-specific components:
- `segmentedControl`
- `shoppingList`
- `emptyStates`
- `horizontalTimeline`
- `monthSelector`
- `dateHeaders`

---

## Screens

Read screen definitions from `screens` in design.json:

Each screen entry contains:
- `variants[]` - Different states/views for the screen
- `layout` - Component arrangement description

Use screen definitions to understand intended information architecture.

---

## Animations

Read animation configuration from `animations` in design.json:

**Principles** (from `animations.principles`):
Apply the array of animation guidance.

**Specifications** (from `animations.specifications`):

| Animation | Properties |
|-----------|------------|
| `pageTransition` | Duration, easing |
| `cardAppear` | Duration, easing, transform |
| `buttonPress` | Duration, transform |
| `tabSwitch` | Duration, easing |

---

## Iconography

Read icon configuration from `iconography` in design.json:

- `style` - Icon family and stroke weight
- `sizes` - sm, md, lg, xl pixel values
- `tabBarIcons` - Navigation icon mappings
- `actionIcons` - Common action icon mappings

---

## Accessibility

Read accessibility requirements from `accessibility` in design.json:

**Color Contrast** (from `accessibility.colorContrast`):
- WCAG requirement level
- Verified contrast ratios

**Touch Targets** (from `accessibility.touchTargets`):
- Minimum size (44x44px typical)
- Recommended size for primary actions

**Motion Preferences** (from `accessibility.motionPreferences`):
- Respect `prefers-reduced-motion` media query
- Disable non-essential animations when required

---

## Responsiveness

Read responsive configuration from `responsiveness` in design.json:

**Breakpoints** (from `responsiveness.breakpoints`):
Named breakpoints with pixel ranges.

**Adaptations** (from `responsiveness.adaptations`):
Per-breakpoint adjustments for:
- Featured image sizes
- Grid columns
- Horizontal padding

---

## Technical Notes

Read platform-specific guidance from `technicalNotes` in design.json:

- Target platform (iOS, Android, Web)
- Safe area insets
- Status bar styling
- System integration requirements

---

## Implementation Workflow

### Step 1: Load Brand Configuration

```
1. Read /brandguidelines/design.json
2. Validate required sections exist (colorSystem, typography minimum)
3. Note any missing optional sections for sensible in-brand extensions
```

### Step 2: Generate CSS Custom Properties

Transform design.json into CSS variables:

```css
:root {
  /* Colors - from colorSystem */
  --bg-primary: [colorSystem.foundation.background.primary.value];
  --bg-secondary: [colorSystem.foundation.background.secondary.value];
  --fg-primary: [colorSystem.foundation.foreground.primary.value];
  --accent-primary: [colorSystem.accent.primary.value];
  /* ... all color tokens */

  /* Typography - from typography */
  --font-display: [typography.fontFamilies.display.family], [fallback];
  --font-body: [typography.fontFamilies.body.family], [fallback];
  /* ... all typography tokens */

  /* Spacing - from spacing.scale */
  --space-xs: [spacing.scale.xs];
  --space-sm: [spacing.scale.sm];
  /* ... */

  /* Borders - from shapes.borderRadius */
  --radius-sm: [shapes.borderRadius.sm];
  --radius-md: [shapes.borderRadius.md];
  /* ... */

  /* Shadows - from shadows */
  --shadow-soft: [shadows.soft];
  --shadow-elevated: [shadows.elevated];
  /* ... */
}
```

### Step 3: Apply Consistently

- Reference CSS variables, never hardcode values
- When a value is not in design.json, derive it from existing tokens
- Document any extensions with comments referencing the source token

### Step 4: Validate Against Brand Rules

Before finalizing:
- [ ] All colors come from colorSystem
- [ ] All fonts match typography configuration
- [ ] Spacing uses defined scale values
- [ ] Components follow their specifications
- [ ] Accessibility requirements are met
- [ ] Motion respects user preferences

---

## Features

### Smart Font Application

- Applies display font family to headings per typography configuration
- Applies body font family to text per typography configuration
- Automatically includes fallback font stacks
- Preserves readability across all systems

### Text Styling

- Display text uses configured display font and scale
- Body text uses configured body font and scale
- Smart color selection based on background
- Preserves text hierarchy from type scale

### Shape and Accent Colors

- Image containers follow shapes.imageContainers configuration
- Non-text shapes use semantic color palette
- Primary accent for CTAs and premium features
- Secondary accent for decorative elements

### Component Styling

All components reference their design.json specifications:
- Buttons follow `components.buttons` exactly
- Badges follow `components.badges` exactly
- Inputs follow `components.inputs` exactly

---

## Design.json Schema Reference

The complete design.json structure supports these top-level sections:

| Section | Required | Purpose |
|---------|----------|---------|
| `appName` | Yes | Project identifier |
| `version` | No | Schema version |
| `lastUpdated` | No | Last modification date |
| `designPhilosophy` | Yes | Core identity and principles |
| `colorSystem` | Yes | All color definitions |
| `typography` | Yes | Font families and scale |
| `spacing` | Yes | Spacing scale and layout |
| `shapes` | Yes | Border radius and containers |
| `shadows` | Yes | Elevation system |
| `components` | No | Component-specific styling |
| `screens` | No | Screen layouts and variants |
| `animations` | No | Motion specifications |
| `iconography` | No | Icon system |
| `accessibility` | No | A11y requirements |
| `responsiveness` | No | Breakpoints and adaptations |
| `technicalNotes` | No | Platform-specific guidance |

See the design.json template in `/brandguidelines/design.json` for the complete structure with all properties documented.
