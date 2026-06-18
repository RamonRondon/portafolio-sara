# Design Specification — Portafolio Sara Vasquez Morales

## Color Palette

| Token | Value | Use |
|-------|-------|-----|
| `--ink` | `#111827` | Primary text |
| `--muted` | `#6b7280` | Secondary text, dates, labels |
| `--paper` | `#ffffff` | Page background |
| `--subtle` | `#f9fafb` | Alternate section background |
| `--accent` | `#4338ca` | Links, interactive highlights |
| `--accent-soft` | `#eef2ff` | Accent background (skill tags) |
| `--line` | `#e5e7eb` | Borders, horizontal rules |

### Contrast Compliance

- `--ink` on `--paper`: 15.4:1 (exceeds WCAG AAA)
- `--muted` on `--paper`: 5.0:1 (meets WCAG AA)
- `--accent` on `--paper`: 8.5:1 (exceeds WCAG AAA)

## Typography

**Font stack (system fonts only — zero CDN):**

```
--font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
```

### Size Hierarchy

| Element | Size | Weight | Letter-spacing |
|---------|------|--------|---------------|
| h1 (name) | 2rem | 700 | -0.025em |
| h2 (section) | 1.125rem | 600 | 0.025em |
| h3 (item title) | 1rem | 600 | normal |
| body | 1rem (16px) | 400 | normal |
| small / labels | 0.875rem | 400 | 0.01em |

## Layout

- **Max content width**: 640px
- **Page padding**: 1.5rem horizontal
- **Section spacing**: 3rem vertical
- **Item spacing**: 1.5rem vertical
- **Responsive breakpoint**: 640px

### Section Order (vertical)

1. Header (name, tagline, contact)
2. Educación
3. Habilidades
4. Experiencia
5. Referencias
6. Footer

## Aesthetic Direction

- Editorial minimalism: content speaks, design disappears
- Generous whitespace — breathing room between sections
- No decorative elements, no icons, no images
- Typography-driven hierarchy
- Subtle separator lines between sections
- Skill tags with soft accent background for visual interest
- Print-friendly (no background colors in print)
