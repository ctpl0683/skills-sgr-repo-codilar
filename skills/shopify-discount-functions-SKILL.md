---
name: shopify-discount-functions
description: Build custom Shopify Discount Functions using Rust or JavaScript (Wasm). Use this skill whenever the user needs to implement discount logic that goes beyond Shopify's built-in discounts — including custom product/order/shipping discounts, tiered pricing, BOGO, volume discounts, customer-tag-based pricing, bundle discounts, or any discount requiring custom computation. Trigger for any mention of Shopify Functions, discount functions, cart transform, order discounts, product discounts, Wasm functions, shopify function run, or custom pricing logic that can't be done via the Discount UI alone.
---

# Shopify Discount Function Development

Shopify Functions let you run custom server-side logic (compiled to WebAssembly) that executes within Shopify's infrastructure. Discount Functions compute which discounts to apply at checkout.

## Function Types

| Function API | Purpose |
|---|---|
| `product_discounts` | Discount specific line items |
| `order_discounts` | Discount the order subtotal |
| `shipping_discounts` | Discount or waive shipping rates |
| `cart_transform` | Expand or merge cart line items |
| `payment_customization` | Show/hide/rename payment methods |
| `delivery_customization` | Show/hide/rename delivery options |

---

## Project Structure

```
my-discount-function/
├── shopify.extension.toml
├── src/
│   └── index.ts (or main.rs)
├── schema.graphql              # Input/output types (auto-generated)
└── input.graphql               # What data to request from Shopify
```

### shopify.extension.toml
```toml
api_version = "2024-07"

[[extensions]]
type = "function"
name = "Volume Discount"
handle = "volume-discount"
api_type = "product_discounts"
api_version = "2024-07"

  [extensions.build]
  command = "cargo wasi build --release"     # For Rust
  # command = "npm run build"                # For JavaScript

  [[extensions.input.variables]]
  name = "percentage"
  type = "Float"

  [[extensions.input.variables]]
  name = "minQuantity"
  type = "Int"
```

---

## JavaScript Implementation

### input.graphql — Request the Data You Need
```graphql
query RunInput($percentage: Float!, $minQuantity: Int!) {
  cart {
    lines {
      id
      quantity
      merchandise {
        ... on ProductVariant {
          id
          product {
            id
            tags
            vendor
          }
        }
      }
      cost {
        amountPerQuantity {
          amount
          currencyCode
        }
      }
    }
  }
}
```

### src/index.ts — Function Logic
```typescript
import type {
  RunInput,
  FunctionRunResult,
  ProductVariantTarget,
  CartLineTarget,
  Discount,
} from "../generated/api";

// Input is auto-typed from input.graphql
export function run(input: RunInput): FunctionRunResult {
  const { cart } = input;
  const percentage = input.percentage ?? 10;
  const minQuantity = input.minQuantity ?? 3;

  const discounts: Discount[] = [];

  for (const line of cart.lines) {
    // Only apply discount if quantity meets threshold
    if (line.quantity >= minQuantity) {
      discounts.push({
        targets: [
          {
            cartLine: {
              id: line.id,
              quantity: line.quantity,
            } as CartLineTarget,
          },
        ],
        value: {
          percentage: { value: percentage.toString() },
        },
        message: `${percentage}% volume discount`,
      });
    }
  }

  return {
    discounts,
    discountApplicationStrategy: "FIRST",
    // Strategies: "FIRST" | "MAXIMUM" | "ALL"
  };
}
```

---

## Common Discount Patterns

### 1. BOGO (Buy X Get Y Free)

```typescript
export function run(input: RunInput): FunctionRunResult {
  const lines = input.cart.lines;
  const discounts: Discount[] = [];

  for (const line of lines) {
    if (line.quantity >= 2) {
      // Get every 2nd unit free
      const freeUnits = Math.floor(line.quantity / 2);
      discounts.push({
        targets: [{ cartLine: { id: line.id, quantity: freeUnits } }],
        value: { percentage: { value: "100" } },
        message: "Buy 1 Get 1 Free",
      });
    }
  }

  return { discounts, discountApplicationStrategy: "ALL" };
}
```

### 2. Customer Tag Discount

```graphql
# input.graphql — also request customer data
query RunInput {
  cart {
    buyerIdentity {
      customer {
        tags
      }
    }
    lines {
      id quantity
      cost { amountPerQuantity { amount } }
    }
  }
}
```

```typescript
export function run(input: RunInput): FunctionRunResult {
  const customer = input.cart.buyerIdentity?.customer;
  const isVIP = customer?.tags.includes("vip") ?? false;

  if (!isVIP) return { discounts: [], discountApplicationStrategy: "FIRST" };

  const discounts = input.cart.lines.map((line) => ({
    targets: [{ cartLine: { id: line.id, quantity: line.quantity } }],
    value: { percentage: { value: "20" } },
    message: "VIP 20% discount",
  }));

  return { discounts, discountApplicationStrategy: "ALL" };
}
```

### 3. Bundle Discount — Discount When Multiple Products Present

```typescript
const BUNDLE_PRODUCT_IDS = new Set([
  "gid://shopify/Product/111",
  "gid://shopify/Product/222",
  "gid://shopify/Product/333",
]);

export function run(input: RunInput): FunctionRunResult {
  const lines = input.cart.lines;
  const presentIds = new Set(
    lines.map((l) => (l.merchandise as any).product?.id)
  );

  // Check all bundle products are in cart
  const hasFullBundle = [...BUNDLE_PRODUCT_IDS].every((id) => presentIds.has(id));

  if (!hasFullBundle) return { discounts: [], discountApplicationStrategy: "FIRST" };

  const bundleLines = lines.filter((l) =>
    BUNDLE_PRODUCT_IDS.has((l.merchandise as any).product?.id)
  );

  const discounts = bundleLines.map((line) => ({
    targets: [{ cartLine: { id: line.id, quantity: line.quantity } }],
    value: { percentage: { value: "15" } },
    message: "Bundle discount — 15% off",
  }));

  return { discounts, discountApplicationStrategy: "ALL" };
}
```

### 4. Tiered Volume Discount

```typescript
function getTierDiscount(quantity: number): number {
  if (quantity >= 20) return 25;
  if (quantity >= 10) return 15;
  if (quantity >= 5) return 10;
  return 0;
}

export function run(input: RunInput): FunctionRunResult {
  const discounts: Discount[] = [];

  for (const line of input.cart.lines) {
    const discountPct = getTierDiscount(line.quantity);
    if (discountPct > 0) {
      discounts.push({
        targets: [{ cartLine: { id: line.id, quantity: line.quantity } }],
        value: { percentage: { value: discountPct.toString() } },
        message: `Volume tier: ${discountPct}% off`,
      });
    }
  }

  return { discounts, discountApplicationStrategy: "FIRST" };
}
```

---

## Shipping Discount Function

```typescript
// For api_type = "shipping_discounts"
export function run(input: RunInput): FunctionRunResult {
  const { cart } = input;
  const totalAmount = parseFloat(cart.cost.totalAmount.amount);

  // Free shipping over $100
  if (totalAmount >= 100) {
    return {
      discounts: cart.deliveryGroups.flatMap((group) =>
        group.deliveryOptions.map((option) => ({
          targets: [{ deliveryOption: { handle: option.handle } }],
          value: { percentage: { value: "100" } },
          message: "Free shipping on orders over $100",
        }))
      ),
      discountApplicationStrategy: "FIRST",
    };
  }

  return { discounts: [], discountApplicationStrategy: "FIRST" };
}
```

---

## Connecting Discount Functions to the Shopify Admin

After deploying, create a discount using the Admin API:

```graphql
mutation CreateDiscount {
  discountAutomaticAppCreate(
    automaticAppDiscount: {
      title: "Volume Discount"
      functionId: "YOUR_FUNCTION_ID"  # From shopify.app.toml / Partner dashboard
      startsAt: "2024-01-01T00:00:00Z"
      metafields: [
        {
          namespace: "$app:volume-discount"
          key: "function-configuration"
          type: "json"
          value: "{\"percentage\": 10, \"minQuantity\": 3}"
        }
      ]
    }
  ) {
    automaticAppDiscount { discountId title }
    userErrors { field message }
  }
}
```

### Reading Metafield Config Inside the Function
```graphql
# input.graphql
query RunInput($metafieldNamespace: String!, $metafieldKey: String!) {
  discountNode {
    metafield(namespace: $metafieldNamespace, key: $metafieldKey) {
      value
    }
  }
  cart { lines { id quantity } }
}
```

```typescript
export function run(input: RunInput): FunctionRunResult {
  const config = JSON.parse(input.discountNode.metafield?.value ?? "{}");
  const percentage = config.percentage ?? 10;
  const minQuantity = config.minQuantity ?? 3;
  // ...
}
```

---

## Development Workflow

```bash
# Scaffold a new function
shopify app generate extension --type function

# Run function locally with sample input
shopify app function run

# Preview function output without deploying
cat input.json | shopify app function run

# Build the Wasm binary
cargo wasi build --release    # Rust
npm run build                  # JavaScript

# Deploy to Shopify
shopify app deploy
```

### input.json — Local Testing
```json
{
  "cart": {
    "lines": [
      {
        "id": "gid://shopify/CartLine/1",
        "quantity": 5,
        "merchandise": {
          "id": "gid://shopify/ProductVariant/123",
          "product": { "id": "gid://shopify/Product/456", "tags": [] }
        },
        "cost": {
          "amountPerQuantity": { "amount": "20.0", "currencyCode": "USD" }
        }
      }
    ]
  },
  "percentage": 10,
  "minQuantity": 3
}
```

---

## Limitations

- Functions have a **5ms execution budget** — keep logic fast and simple
- Functions **cannot make network calls** — all data must come via `input.graphql`
- Functions **cannot write to the database** — use webhooks for side effects
- Maximum input payload: **64KB**
- Maximum output payload: **10KB**

---

## Discount Application Strategy

| Strategy | Behavior |
|---|---|
| `FIRST` | Only the first matching discount applies per target |
| `MAXIMUM` | The discount with the highest value applies per target |
| `ALL` | All matching discounts stack (additive) |

---

## References

- [Shopify Functions Overview](https://shopify.dev/docs/apps/functions)
- [Discount Function API](https://shopify.dev/docs/api/functions/reference/product-discounts)
- [Function Input Query](https://shopify.dev/docs/apps/functions/input-output)
- [Testing Functions Locally](https://shopify.dev/docs/apps/functions/testing-and-debugging)
