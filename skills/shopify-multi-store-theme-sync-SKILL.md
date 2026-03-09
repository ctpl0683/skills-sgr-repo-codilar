---
name: shopify-multi-store-theme-sync
description: Manage, synchronize, and maintain Shopify theme code across multiple regional or brand storefronts. Use this skill whenever the user needs to keep themes in sync across stores — including setting up a shared theme base, pushing region-specific overrides, managing locale/currency/market differences, scripting deployments with Shopify CLI or GitHub Actions, resolving merge conflicts between store-specific customizations, or ensuring consistent feature rollouts across multiple Shopify stores. Trigger for any mention of multi-store, multi-region, theme sync, shared theme base, regional overrides, or deploying to multiple Shopify stores.
---

# Multi-Store Theme Synchronization

## Purpose
Ensure consistency across multiple regional theme deployments while allowing store-specific overrides for language, currency, layout, or market-specific features.

## Core Strategy

Multi-store theme sync works best with a **monorepo + overlay** approach:

```
theme-monorepo/
├── base/                   # Shared source of truth
│   ├── layout/
│   ├── sections/
│   ├── snippets/
│   ├── assets/
│   └── config/
├── stores/
│   ├── store-us/           # US store overrides
│   │   ├── locales/        # en.default.json
│   │   └── config/         # settings_data.json
│   ├── store-eu/           # EU store overrides
│   │   ├── locales/        # de.default.json, fr.json
│   │   └── sections/       # EU-specific section overrides
│   └── store-ae/           # UAE store overrides
├── scripts/
│   ├── build.sh            # Merge base + store overlay
│   └── deploy.sh           # Push to store via CLI
└── .github/
    └── workflows/
        └── deploy.yml
```

---

## Build Script — Merge Base + Store Overrides

```bash
#!/usr/bin/env bash
# scripts/build.sh
# Usage: ./scripts/build.sh store-us

STORE=$1
if [ -z "$STORE" ]; then
  echo "Usage: ./scripts/build.sh <store-name>"
  exit 1
fi

BUILD_DIR="dist/$STORE"

echo "Building theme for $STORE..."

# Start with base theme
rm -rf "$BUILD_DIR"
cp -r base/ "$BUILD_DIR"

# Apply store-specific overrides (store files take precedence)
if [ -d "stores/$STORE" ]; then
  cp -r "stores/$STORE/"* "$BUILD_DIR/"
fi

echo "Build complete: $BUILD_DIR"
```

---

## Deploy Script — Push to Shopify Store

```bash
#!/usr/bin/env bash
# scripts/deploy.sh
# Usage: ./scripts/deploy.sh store-us production

STORE=$1
ENV=${2:-development}  # 'development' | 'production'

# Map store name to .myshopify.com domain
declare -A STORE_DOMAINS
STORE_DOMAINS["store-us"]="mystore-us.myshopify.com"
STORE_DOMAINS["store-eu"]="mystore-eu.myshopify.com"
STORE_DOMAINS["store-ae"]="mystore-ae.myshopify.com"

DOMAIN="${STORE_DOMAINS[$STORE]}"

if [ -z "$DOMAIN" ]; then
  echo "Unknown store: $STORE"
  exit 1
fi

BUILD_DIR="dist/$STORE"

if [ ! -d "$BUILD_DIR" ]; then
  echo "Build directory not found. Run build.sh first."
  exit 1
fi

echo "Deploying $STORE to $DOMAIN ($ENV)..."

if [ "$ENV" = "production" ]; then
  # Push and publish (make live)
  shopify theme push \
    --store="$DOMAIN" \
    --path="$BUILD_DIR" \
    --theme="Main Theme" \
    --publish
else
  # Push as unpublished preview
  shopify theme push \
    --store="$DOMAIN" \
    --path="$BUILD_DIR" \
    --unpublished
fi

echo "Done: $STORE deployed to $DOMAIN"
```

---

## GitHub Actions — Automated Deployment

```yaml
# .github/workflows/deploy.yml
name: Deploy Themes

on:
  push:
    branches:
      - main        # Deploy all stores on main
  workflow_dispatch:
    inputs:
      store:
        description: "Store to deploy (e.g. store-us)"
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        store: [store-us, store-eu, store-ae]

    steps:
      - uses: actions/checkout@v4

      - name: Install Shopify CLI
        run: npm install -g @shopify/cli @shopify/theme

      - name: Build theme for ${{ matrix.store }}
        run: bash scripts/build.sh ${{ matrix.store }}

      - name: Deploy to ${{ matrix.store }}
        env:
          SHOPIFY_CLI_THEME_TOKEN: ${{ secrets[format('SHOPIFY_TOKEN_{0}', matrix.store)] }}
        run: |
          shopify theme push \
            --store="${{ vars[format('STORE_DOMAIN_{0}', matrix.store)] }}" \
            --path="dist/${{ matrix.store }}" \
            --theme="Main Theme" \
            --publish \
            --no-color
```

> **GitHub Secrets required per store:**
> `SHOPIFY_TOKEN_STORE_US`, `SHOPIFY_TOKEN_STORE_EU`, `SHOPIFY_TOKEN_STORE_AE`
>
> **GitHub Variables:**
> `STORE_DOMAIN_STORE_US=mystore-us.myshopify.com`, etc.

---

## Managing Regional Differences

### 1. Locales / Translations
Each store has its own `locales/` folder:
```
stores/store-us/locales/en.default.json
stores/store-eu/locales/de.default.json
stores/store-eu/locales/fr.json
stores/store-ae/locales/ar.json
```

Liquid uses translation keys automatically:
```liquid
{{ 'sections.header.cart' | t }}
{{ 'products.product.add_to_cart' | t }}
```

### 2. Store-Specific Section Overrides
If EU needs a GDPR consent banner that US doesn't:
```
stores/store-eu/sections/gdpr-banner.liquid  ← Only in EU build
stores/store-eu/snippets/cookie-consent.liquid
```

### 3. Conditional Logic in Shared Code
For small differences, use `shop.metafields` or a settings flag:
```liquid
{%- assign region = shop.metafields.custom.region.value -%}

{%- if region == 'ae' -%}
  {%- assign show_vat = true -%}
{%- endif -%}

{% if show_vat %}
  <p>VAT included</p>
{% endif %}
```

### 4. Currency and Market Differences
```liquid
{# Shopify Markets handles currency automatically #}
{{ cart.total_price | money_with_currency }}

{# Check current market #}
{% if localization.market.handle == 'ae' %}
  <p>Free shipping on orders over AED 200</p>
{% elsif localization.market.handle == 'eu' %}
  <p>Free shipping on orders over €50</p>
{% endif %}
```

---

## Diff & Audit — Finding Divergence Between Stores

```bash
#!/usr/bin/env bash
# scripts/diff-stores.sh
# Compare two store builds to find divergence

STORE_A="dist/store-us"
STORE_B="dist/store-eu"

echo "=== Files only in $STORE_A ==="
diff -rq "$STORE_A" "$STORE_B" | grep "Only in $STORE_A"

echo ""
echo "=== Files only in $STORE_B ==="
diff -rq "$STORE_A" "$STORE_B" | grep "Only in $STORE_B"

echo ""
echo "=== Files that differ ==="
diff -rq --exclude="*.json" "$STORE_A" "$STORE_B" | grep "^Files"
```

---

## Pulling Live Changes Back to Base

If a developer edits a theme directly in the Shopify admin (not via CLI), pull it back and reconcile:

```bash
# Pull the live theme from a store
shopify theme pull \
  --store="mystore-us.myshopify.com" \
  --path="tmp/live-us"

# Diff against current base
diff -r base/ tmp/live-us/ --exclude="*.json" --exclude="locales"

# Cherry-pick changes into base/
# Then rebuild all stores
```

---

## Best Practices

- **Never edit themes directly in Shopify admin** — always push via CLI to maintain source-of-truth
- **Keep `settings_data.json` store-specific** — theme settings differ per store (logos, colors, content)
- **Share Liquid logic, diverge on content** — business logic in `base/`, copy/content in `stores/`
- **Tag releases** — `git tag v1.2.0-eu` after each successful production deploy
- **Preview before publish** — push unpublished first, QA via the Shopify preview URL, then publish
- **Lock base sections during active promotions** — add a comment header or `.lock` marker file

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `--publish` flag fails | Check that the theme name (`--theme`) matches exactly |
| Store-specific file not applying | Confirm `cp -r stores/$STORE/* dist/$STORE/` runs after base copy |
| Settings reset on push | Always include `config/settings_data.json` in store overlay |
| CLI auth fails in CI | Use `SHOPIFY_CLI_THEME_TOKEN` env var with a Theme Access password |
| Locale fallback missing | Ensure `en.default.json` always exists in every store build |

## References

- [Shopify CLI Theme Commands](https://shopify.dev/docs/api/shopify-cli/theme)
- [Theme Access Passwords](https://shopify.dev/docs/themes/tools/theme-access)
- [Shopify Markets](https://shopify.dev/docs/apps/markets)
- [Localization in Themes](https://shopify.dev/docs/themes/architecture/locales)
