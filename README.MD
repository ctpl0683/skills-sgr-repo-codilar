# Shopify Development Skills Reference

A comprehensive collection of AI-assisted development skills for Shopify platform development. These skill files provide structured guidance, code patterns, and best practices for building on Shopify's ecosystem.

---

## 📚 Skills Overview

| Skill | Description |
|-------|-------------|
| [Hydrogen Feature Development](#-hydrogen-feature-development) | Build headless Shopify storefronts with React & Remix |
| [Shopify App Development](#-shopify-app-development) | Create embedded apps with Remix, Polaris & Admin API |
| [Checkout UI Extensions](#-checkout-ui-extensions) | Customize checkout with sandboxed React components |
| [Discount Functions](#-discount-functions) | Implement custom discount logic with WebAssembly |
| [Liquid Theme Development](#-liquid-theme-development) | Build Online Store 2.0 themes with Liquid |
| [Multi-Store Theme Sync](#-multi-store-theme-sync) | Manage themes across multiple regional stores |

---

## 🚀 Hydrogen Feature Development

**File:** `skills/hydrogen-feature-development-SKILL.md`

Build features, routes, components, and data-fetching logic for Shopify Hydrogen (Remix-based) storefronts.

### When to Use
- Working on a Hydrogen project
- Building custom routes, product pages, collections, or search
- Implementing cart functionality or customer accounts
- Using Storefront API GraphQL queries
- Server-side rendering patterns

### Key Topics Covered
- **Project Structure** — Routes, components, lib, and styles organization
- **Storefront Client** — Using `context.storefront.query()` for data fetching
- **Product Detail Pages** — Variant selectors, images, pricing
- **Cart Actions** — Add, update, remove lines with `CartForm`
- **Predictive Search** — API routes for search suggestions
- **Metafield Access** — Querying custom product data
- **Customer Accounts** — Order history and account management
- **SEO Meta Tags** — Using `getSeoMeta()` for proper SEO
- **Performance Patterns** — `defer()`, caching strategies

### Tech Stack
- React + Remix
- `@shopify/hydrogen`
- Storefront API (GraphQL)
- `@shopify/remix-oxygen`

---

## 🛠️ Shopify App Development

**File:** `skills/shopify-app-development-SKILL.md`

Develop embedded Shopify apps using Remix and Polaris for the admin UI.

### When to Use
- Building or modifying a Shopify app
- Setting up OAuth/session management
- Making Admin API queries
- Handling webhooks
- Creating embedded UI with App Bridge and Polaris
- Implementing billing or app proxy

### Key Topics Covered
- **App Configuration** — `shopify.server.ts` setup with session storage
- **Route Patterns** — Embedded pages with Admin API queries
- **Actions & Mutations** — Updating products, orders via GraphQL
- **Webhook Handling** — Registering and processing webhooks
- **Polaris UI** — Forms, resource lists, pagination, banners
- **Billing API** — Subscription plans and payment handling
- **App Proxy** — Storefront-accessible endpoints with HMAC verification
- **CLI Commands** — `shopify app dev`, `deploy`, `generate extension`

### Tech Stack
- Remix (`@shopify/shopify-app-remix`)
- Polaris (`@shopify/polaris`)
- App Bridge
- Admin GraphQL API
- Prisma (session storage)

---

## ✅ Checkout UI Extensions

**File:** `skills/shopify-checkout-ui-extensions-SKILL.md`

Build, customize, and debug Shopify Checkout UI Extensions using the Extensions API.

### When to Use
- Adding custom UI to Shopify checkout
- Building custom fields, validation, or banners
- Creating upsells, consent checkboxes, or order summaries
- Working with checkout surfaces (pre-purchase, post-purchase, thank-you)

### Key Topics Covered
- **Extension Architecture** — File structure and `shopify.extension.toml`
- **Extension Targets** — Where extensions render (delivery address, payment, cart lines)
- **Component Patterns** — `BlockStack`, `TextField`, `Banner`, `Button`
- **Cart Attributes** — Saving custom data with `useApplyAttributeChange`
- **Validation** — Blocking checkout progress with `useBuyerJourneyIntercept`
- **Upsells** — Adding products with `useApplyCartLinesChange`
- **Metafields** — Reading product metafields in checkout
- **Session Tokens** — Authenticated API calls from extensions

### Available Components
- **Layout:** `BlockStack`, `InlineStack`, `Grid`, `View`, `Divider`
- **Typography:** `Text`, `Heading`
- **Input:** `TextField`, `Select`, `Checkbox`, `ChoiceList`, `DatePicker`
- **Actions:** `Button`, `Link`
- **Feedback:** `Banner`, `Badge`, `SkeletonText`
- **Media:** `Image`, `Icon`, `ProductThumbnail`

### Tech Stack
- `@shopify/ui-extensions-react/checkout`
- Sandboxed Worker runtime (no DOM APIs)

---

## 💰 Discount Functions

**File:** `skills/shopify-discount-functions-SKILL.md`

Build custom Shopify Discount Functions using Rust or JavaScript (compiled to WebAssembly).

### When to Use
- Implementing discount logic beyond built-in discounts
- Building tiered pricing, BOGO, volume discounts
- Customer-tag-based pricing
- Bundle discounts
- Custom shipping discounts

### Key Topics Covered
- **Function Types** — Product, order, shipping discounts, cart transform
- **Project Structure** — `input.graphql`, `src/index.ts`, `shopify.extension.toml`
- **Input Queries** — Requesting cart, customer, and metafield data
- **Discount Patterns:**
  - Volume/tiered discounts
  - BOGO (Buy X Get Y)
  - Customer tag discounts
  - Bundle discounts
  - Free shipping thresholds
- **Admin Integration** — Creating discounts via GraphQL mutations
- **Metafield Configuration** — Dynamic discount settings
- **Local Testing** — Using `shopify app function run` with `input.json`

### Discount Application Strategies
| Strategy | Behavior |
|----------|----------|
| `FIRST` | Only the first matching discount applies |
| `MAXIMUM` | Highest value discount applies |
| `ALL` | All matching discounts stack |

### Limitations
- **5ms execution budget**
- No network calls
- No database writes
- 64KB max input, 10KB max output

---

## 🎨 Liquid Theme Development

**File:** `skills/shopify-liquid-theme-feature-development-SKILL.md`

Build, customize, and debug features in Shopify Liquid themes (Online Store 2.0).

### When to Use
- Building new sections, blocks, or snippets
- Working with product/collection/cart templates
- Implementing predictive search or custom filters
- Adding free gift functionality
- Any `.liquid` or JSON template work

### Key Topics Covered
- **Theme File Structure** — Layout, templates, sections, snippets, assets
- **Liquid Fundamentals** — Variables, filters, control flow, assignments
- **Section Architecture** — Schema settings, blocks, presets
- **Metafields in Liquid** — Accessing product/customer metafields
- **Ajax API Patterns:**
  - Add to cart
  - Update cart lines
  - Fetch cart
  - Predictive search
- **Common Features:**
  - Free gift by cart threshold
  - Custom variant selectors
- **Schema Setting Types** — Complete reference table

### Schema Setting Types
| Type | Usage |
|------|-------|
| `text` | Single-line string |
| `textarea` | Multi-line string |
| `richtext` | HTML editor |
| `image_picker` | Image object |
| `color` | Hex color |
| `collection` | Collection handle |
| `product` | Product object |
| `range` | Slider with min/max |
| `select` | Dropdown options |
| `checkbox` | Boolean |

---

## 🌍 Multi-Store Theme Sync

**File:** `skills/shopify-multi-store-theme-sync-SKILL.md`

Manage, synchronize, and maintain Shopify theme code across multiple regional or brand storefronts.

### When to Use
- Keeping themes in sync across multiple stores
- Setting up a shared theme base with regional overrides
- Managing locale/currency/market differences
- Scripting deployments with Shopify CLI or GitHub Actions
- Resolving merge conflicts between store customizations

### Key Topics Covered
- **Monorepo Strategy** — Base theme + store-specific overlays
- **Build Scripts** — Merging base with store overrides
- **Deploy Scripts** — Pushing to stores via Shopify CLI
- **GitHub Actions** — Automated multi-store deployment
- **Regional Differences:**
  - Locales and translations
  - Store-specific section overrides
  - Conditional logic with metafields
  - Currency and market handling
- **Diff & Audit** — Finding divergence between stores
- **Pulling Live Changes** — Reconciling admin edits back to base

### Directory Structure
```
theme-monorepo/
├── base/                   # Shared source of truth
├── stores/
│   ├── store-us/           # US overrides
│   ├── store-eu/           # EU overrides
│   └── store-ae/           # UAE overrides
├── scripts/
│   ├── build.sh
│   └── deploy.sh
└── .github/workflows/
```

### Best Practices
- Never edit themes directly in Shopify admin
- Keep `settings_data.json` store-specific
- Share Liquid logic, diverge on content
- Tag releases after successful deploys
- Preview before publish

---

## 🔗 Quick Reference Links

### Official Documentation
- [Hydrogen Docs](https://shopify.dev/docs/custom-storefronts/hydrogen)
- [Shopify App Remix](https://shopify.dev/docs/api/shopify-app-remix)
- [Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions)
- [Shopify Functions](https://shopify.dev/docs/apps/functions)
- [Liquid Reference](https://shopify.dev/docs/api/liquid)
- [Theme Architecture](https://shopify.dev/docs/themes/architecture)

### APIs
- [Storefront API](https://shopify.dev/docs/api/storefront)
- [Admin GraphQL API](https://shopify.dev/docs/api/admin-graphql)
- [Ajax API](https://shopify.dev/docs/api/ajax)

### Tools & Libraries
- [Polaris Components](https://polaris.shopify.com/components)
- [App Bridge](https://shopify.dev/docs/api/app-bridge-library)
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)

---

## 📁 Repository Structure

```
skills/
├── README.MD                                          # This file
└── skills/
    ├── hydrogen-feature-development-SKILL.md          # Hydrogen/Remix storefronts
    ├── shopify-app-development-SKILL.md               # Embedded app development
    ├── shopify-checkout-ui-extensions-SKILL.md        # Checkout customization
    ├── shopify-discount-functions-SKILL.md            # Custom discount logic
    ├── shopify-liquid-theme-feature-development-SKILL.md  # Liquid themes
    └── shopify-multi-store-theme-sync-SKILL.md        # Multi-store management
```

---

## 🚦 Getting Started

1. **Identify your task** — Determine which area of Shopify development you're working on
2. **Find the relevant skill** — Use the overview table above to locate the right skill file
3. **Read the skill file** — Each file contains patterns, code examples, and best practices
4. **Apply the patterns** — Use the provided code snippets as starting points for your implementation

---

## 💡 Usage Tips

- **Code Examples** — All skill files include production-ready code patterns
- **Error Handling** — Common errors and fixes are documented in each skill
- **References** — Each skill links to official Shopify documentation for deeper learning
- **Debugging** — Tips for debugging specific to each development area are included

---

*These skills are designed to accelerate Shopify development by providing structured, actionable guidance for common development scenarios.*
