---
name: julienne-brand-guidelines
description: Applies Julienne's brand colors and typography to any artifact that may benefit from the app's editorial elegance and culinary warmth. Use it when brand colors, style guidelines, visual formatting, or design standards apply.
license: Complete terms in LICENSE.txt
---

# Julienne Brand Styling

## Overview

To access Julienne's official brand identity and style resources, use this skill.

Julienne embodies editorial elegance meets culinary warmth. The design language draws inspiration from high-end food magazines and lifestyle publications, combining sophisticated typography with warm, organic aesthetics. The interface prioritizes photography and content, using generous whitespace and restrained color to let recipes take center stage.

**Keywords**: branding, corporate identity, visual identity, post-processing, styling, brand colors, typography, Julienne brand, visual formatting, visual design, culinary, recipe app, editorial design

## Design Philosophy

### Core Identity
- Editorial sophistication with accessible warmth
- Photography-forward content hierarchy
- Timeless elegance over trendy minimalism
- Culinary authenticity through visual craft

### Design Principles

1. **Content Reverence**: Photography and recipe content are sacred. UI elements should support, never compete with, the culinary imagery.

2. **Quiet Confidence**: The interface speaks softly but carries visual authority. Restrained color palette, generous spacing, and elegant typography convey premium quality without shouting.

3. **Temporal Connection**: The calendar-based discovery model connects users to the rhythm of cooking, making meal planning feel intentional rather than transactional.

4. **Organic Warmth**: Every design decision should feel handcrafted and warm—rounded shapes, earthy tones, and soft shadows create an inviting atmosphere.

## Brand Guidelines

### Colors

**Background Colors:**

- Background Primary: `#F5F2ED` - Main app background, creates warm canvas
- Background Secondary: `#FFFFFF` - Card backgrounds, elevated surfaces
- Background Tertiary: `#FAF9F7` - Subtle section differentiation

**Foreground Colors:**

- Foreground Primary: `#1A1A1A` - Headlines, primary text, high emphasis
- Foreground Secondary: `#6B6B6B` - Supporting text, metadata
- Foreground Tertiary: `#9B9B9B` - Placeholder text, disabled states

**Accent Colors:**

- Burnt Orange: `#E8784A` - Pro badges, active tab indicators, CTAs, premium features (primary accent)
- Burnt Orange Light: `#FDEEE8` - Pro badge background, accent tints
- Warm Gold: `#D4A574` - Stylized date numbers, decorative accents (secondary accent)

**Border Colors:**

- Subtle: `#E8E5E0` - Light separators
- Medium: `#D4D0C9` - Standard borders
- Strong: `#B8B3AA` - Emphasized borders

**Shadow:**

- Default: `rgba(0, 0, 0, 0.06)` - Card elevation, floating elements

### Color Application Rules

- Never use pure black (#000000) for text—always warm charcoal (#1A1A1A)
- Background warmth should be subtle—avoid overtly yellow or beige
- Accent orange reserved for premium features and primary actions only
- Maintain high contrast (WCAG AA) despite warm palette

### Typography

**Font Families:**

- **Display/Headings**: Playfair Display (fallback: Georgia, 'Times New Roman', serif)
  - Usage: App name, section headers, date numbers
  - Character: Elegant, editorial, timeless

- **Body Text**: SF Pro Text (fallback: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif)
  - Usage: All body text, UI labels, metadata

- **Monospace**: SF Mono (fallback: 'Menlo', 'Consolas', monospace)
  - Usage: Timestamps, quantities (if needed)

**Type Scale:**

| Name | Size | Weight | Line Height | Usage |
|------|------|--------|-------------|-------|
| Display XL | 72px | 300 | 1.0 | Hero date numbers (01, 04.29) |
| Display L | 36px | 400 | 1.2 | App name "Julienne", section titles |
| Display M | 28px | 400 | 1.25 | Date headers (04.28, 05.20) |
| Heading L | 20px | 600 | 1.3 | Recipe titles in featured cards |
| Heading M | 17px | 600 | 1.35 | Recipe titles in list items |
| Body | 15px | 400 | 1.5 | Primary body text, descriptions |
| Body Small | 13px | 400 | 1.4 | Metadata, cook times, secondary info |
| Caption | 11px | 500 | 1.3 | Tab labels, small caps, year indicators |
| Micro | 10px | 500 | 1.2 | Year labels (uppercase, 0.05em letter-spacing) |

### Shapes & Spacing

**Border Radius:**

- Small: `8px` - Subtle rounding
- Medium: `12px` - Standard cards, inputs
- Large: `16px` - Content cards, modal sheets
- Extra Large: `20px` - Prominent containers
- Full: `9999px` - Pills, buttons, circular elements

**Image Containers:**

Circular image containers are a distinctive brand element—they create softness and differentiate from typical rectangular food photography.

- Hero: 240px diameter
- Grid: 120px diameter
- List: 56px diameter
- Ingredient: 48px diameter

**Shadows:**

- Subtle: `0 1px 3px rgba(0, 0, 0, 0.04)` - Buttons
- Soft: `0 2px 8px rgba(0, 0, 0, 0.06)` - Cards
- Medium: `0 4px 16px rgba(0, 0, 0, 0.08)` - Tab bar
- Elevated: `0 8px 24px rgba(0, 0, 0, 0.10)` - Modals

**Spacing Scale:**

- xxs: 4px
- xs: 8px
- sm: 12px
- md: 16px
- lg: 20px
- xl: 24px
- xxl: 32px
- xxxl: 40px
- huge: 48px

## Features

### Smart Font Application

- Applies Playfair Display font to display text and headings
- Applies SF Pro Text font to body text and UI labels
- Automatically falls back to system fonts if custom fonts unavailable
- Preserves readability across all systems

### Text Styling

- Display text (28pt+): Playfair Display font, light to regular weight
- Body text: SF Pro Text font
- Smart color selection based on background
- Preserves text hierarchy and formatting
- Date numbers use thin stroke weight with warm gold for period separators

### Shape and Accent Colors

- Circular image containers for photography
- Non-text shapes use warm color palette
- Primary accent (burnt orange) for CTAs and premium features
- Secondary accent (warm gold) for decorative elements
- Maintains visual interest while staying on-brand

### Component Styling

**Buttons:**
- Primary: Dark background (#1A1A1A), white text, full border radius (pill shape)
- Secondary: Transparent background, dark text, medium border
- Ghost: Transparent background, dark text, no border

**Badges:**
- Pro badge: Burnt orange (#E8784A) background, white text, pill shape
- Filter badges: Dark when active, outlined when inactive

## Technical Details

### Font Management

- Uses system-installed Playfair Display and SF Pro fonts when available
- Provides automatic fallback to Georgia (display) and system sans-serif (body)
- No font installation required - works with existing system fonts
- For best results, pre-install Playfair Display font in your environment

### Color Application

- Uses RGB/Hex color values for precise brand matching
- Applied via standard CSS/styling libraries
- Maintains color fidelity across different systems
- Respects WCAG AA contrast requirements

### Accessibility

- Color contrast verified: Primary text on background 11.5:1
- Minimum touch targets: 44x44px
- Respects prefers-reduced-motion for animations
- Dynamic Type support recommended

### Animation Guidelines

- Subtle and purposeful—never decorative
- Fast enough to feel responsive (200-300ms)
- Ease-out curves for natural deceleration
- Page transitions: 300ms ease-out
- Button press: 100ms scale(0.98)
