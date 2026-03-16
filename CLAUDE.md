# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a custom Shopify theme based on Dawn, with custom components prefixed with `coca-` or `cc-`. The theme is designed for a Japanese fashion e-commerce store.

## Development Commands

Shopify CLI is used for theme development. Common commands:

```bash
# Preview theme locally
shopify theme dev

# Push changes to Shopify
shopify theme push

# Pull latest changes from Shopify
shopify theme pull

# Check for theme issues
shopify theme check
```

## Directory Structure

```
├── assets/           # CSS, JS, images, and SVGs
├── config/           # Theme settings (settings_schema.json, settings_data.json)
├── layout/           # Base layout (theme.liquid)
├── locales/          # Translation files
├── sections/         # Reusable page sections
├── snippets/         # Small reusable components
└── templates/        # Page templates (JSON format)
```

## Naming Conventions

### Custom Components
- **Sections**: Use `-coca` suffix (e.g., `main-product-coca.liquid`, `related-products-coca.liquid`)
- **Snippets**: Use `coca-` prefix (e.g., `coca-breadcrumbs.liquid`, `coca-icon.liquid`)
- **CSS files**: Use `coca-` or `cc-` prefix (e.g., `coca-wishlist.css`, `cc-hero-slider.css`)
- **JS files**: Use `coca-` prefix (e.g., `coca-utils.js`, `coca-wishlist.js`)

### CSS Class Naming
- Custom classes use `coca-` prefix (e.g., `.coca-product__accordion`, `.coca-cart-count`)

## Key Files

### Global Utilities
- `assets/coca-utils.js` - Shared utility functions (accordion toggle, share, notifications, cart count)
- `layout/theme.liquid` - Main layout file, loads global styles and scripts

### Product Page
- `sections/main-product-coca.liquid` - Main product section
- `assets/product-coca.css` - Product page styles
- `snippets/card-product-coca.liquid` - Product card component
- `assets/card-product-coca.css` - Product card styles

### Cart
- `snippets/cart-drawer.liquid` - Cart drawer component
- `assets/cart-drawer.js` - Cart drawer functionality
- `assets/component-cart-drawer.css` - Cart drawer styles

### Wishlist
- `assets/coca-wishlist.js` - Wishlist functionality
- `assets/coca-wishlist.css` - Wishlist styles

## Liquid Template Patterns

### Section Schema
Each section file includes a `{% schema %}` block at the end defining settings:
- `name`: Section display name
- `settings`: Array of configurable options
- `blocks`: Repeatable content blocks (for sliders, lists, etc.)
- `presets`: Default configurations for adding section in theme editor

### Rendering Snippets
```liquid
{% render 'snippet-name', param: value %}
```

### Asset Loading
```liquid
{{ 'filename.css' | asset_url | stylesheet_tag }}
{{ 'filename.js' | asset_url | script_tag }}
```

### Section Inclusion in Templates
Templates are JSON files that reference sections:
```json
{
  "sections": {
    "main": {
      "type": "section-name",
      "settings": { ... }
    }
  },
  "order": ["main"]
}
```

## Integrated Apps

- **Judge.me Reviews** - Product review system, integrated via Shopify app blocks

## Styles Architecture

- `base.css` - Base/reset styles
- `component-*.css` - Shared component styles from Dawn
- Custom `coca-*.css` / `cc-*.css` - Project-specific styles

CSS variables are defined in `layout/theme.liquid` using Shopify settings for colors, fonts, spacing, etc.

## JavaScript Notes

- Global cart routes are exposed in `theme.liquid` via `window.routes`
- Use `cocaRefreshCartCount()` to update cart badges after cart operations
- Use `cocaShowNotification(message)` for toast notifications (requires `#coca-notification` element)
