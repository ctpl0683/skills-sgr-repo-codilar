---
name: shopify-checkout-ui-extensions
description: Build, customize, and debug Shopify Checkout UI Extensions using the Extensions API. Use this skill whenever the user wants to add custom UI to Shopify checkout — including custom fields, validation, banners, order summaries, delivery customizations, upsells, consent checkboxes, or any checkout surface like pre-purchase, post-purchase, order status, or thank-you pages. Trigger this skill for tasks involving @shopify/ui-extensions, @shopify/ui-extensions-react, checkout targets, extension points, Checkout::DeliveryAddress::RenderBefore, Checkout::Dynamic::Render, or any mention of checkout customization beyond standard theme settings.
---

# Checkout UI Extensions

Shopify Checkout UI Extensions let you inject custom React components into protected checkout surfaces using a sandboxed runtime. They do NOT use standard React DOM — they use Shopify's Remote UI bridge.

## Extension Architecture

```
my-extension/
├── shopify.extension.toml       # Extension config & targets
├── src/
│   └── Checkout.tsx             # Main extension component
└── locales/
    └── en.default.json          # i18n strings
```

### shopify.extension.toml Structure
```toml
api_version = "2024-07"

[[extensions]]
type = "ui_extension"
name = "My Extension"
handle = "my-extension"

[[extensions.targeting]]
module = "./src/Checkout.tsx"
target = "purchase.checkout.block.render"   # or other valid target
```

## Key Concepts

### Extension Targets (Surfaces)
| Target | When it renders |
|---|---|
| `purchase.checkout.block.render` | Dynamic block — placed via checkout editor |
| `purchase.checkout.delivery-address.render-before` | Above delivery address |
| `purchase.checkout.payment-method-list.render-before` | Above payment methods |
| `purchase.checkout.cart-line-item.render-after` | Below each line item |
| `purchase.thank-you.block.render` | Thank-you page |
| `customer-account.order-status.block.render` | Order status page |

### Component Import Pattern
```tsx
import {
  reactExtension,
  useApi,
  BlockStack,
  Text,
  TextField,
  Button,
  Banner,
  useCartLines,
  useApplyAttributeChange,
  useInstructions,
  useTranslate,
} from "@shopify/ui-extensions-react/checkout";

export default reactExtension("purchase.checkout.block.render", () => <App />);
```

### useApi Hook — Core Data Access
```tsx
const {
  shop,          // shop.myshopifyDomain, shop.name
  cart,          // cart.lines, cart.cost
  buyerIdentity, // email, phone, customer
  lines,         // cart lines (use useCartLines() shorthand)
  attributes,    // cart attributes
  note,          // order note
  discountCodes, // applied discounts
  delivery,      // delivery groups, selected method
  i18n,          // localization
} = useApi();
```

## Common Patterns

### 1. Custom Text Field Saved to Cart Attributes
```tsx
import {
  reactExtension,
  useApplyAttributeChange,
  TextField,
  BlockStack,
} from "@shopify/ui-extensions-react/checkout";

export default reactExtension("purchase.checkout.block.render", () => <GiftMessage />);

function GiftMessage() {
  const applyAttributeChange = useApplyAttributeChange();

  const handleChange = async (value: string) => {
    await applyAttributeChange({
      key: "gift-message",
      type: "updateAttribute",
      value,
    });
  };

  return (
    <BlockStack>
      <TextField label="Gift message" onChange={handleChange} multiline={3} />
    </BlockStack>
  );
}
```

### 2. Validation — Block Checkout Progress
```tsx
import {
  reactExtension,
  useBuyerJourneyIntercept,
  useCartLines,
  Banner,
  BlockStack,
} from "@shopify/ui-extensions-react/checkout";
import { useState } from "react";

export default reactExtension("purchase.checkout.block.render", () => <Validator />);

function Validator() {
  const [error, setError] = useState<string | null>(null);
  const lines = useCartLines();

  useBuyerJourneyIntercept(({ canBlockProgress }) => {
    if (!canBlockProgress) return { behavior: "allow" };

    const hasRestricted = lines.some(l =>
      l.merchandise.product.vendor === "Restricted Brand"
    );

    if (hasRestricted) {
      setError("One or more items cannot be shipped to your address.");
      return { behavior: "block", reason: "Restricted item" };
    }

    setError(null);
    return { behavior: "allow" };
  });

  return error ? (
    <BlockStack>
      <Banner status="critical">{error}</Banner>
    </BlockStack>
  ) : null;
}
```

### 3. Upsell / Product Offer
```tsx
import {
  reactExtension,
  useApi,
  ProductThumbnail,
  InlineStack,
  Text,
  Button,
  BlockStack,
  useApplyCartLinesChange,
} from "@shopify/ui-extensions-react/checkout";

export default reactExtension("purchase.checkout.block.render", () => <Upsell />);

function Upsell() {
  const applyCartLinesChange = useApplyCartLinesChange();

  const addProduct = () => {
    applyCartLinesChange({
      type: "addCartLine",
      merchandiseId: "gid://shopify/ProductVariant/VARIANT_ID",
      quantity: 1,
    });
  };

  return (
    <BlockStack border="base" padding="base" cornerRadius="base">
      <InlineStack blockAlignment="center">
        <Text size="medium" emphasis="bold">Add Gift Wrapping</Text>
        <Button kind="secondary" onPress={addProduct}>Add — $5</Button>
      </InlineStack>
    </BlockStack>
  );
}
```

### 4. Reading Metafields
```tsx
import { useCartLineTarget, useMetafield } from "@shopify/ui-extensions-react/checkout";

// Product metafield on a cart line
function LineDetails() {
  const target = useCartLineTarget();
  const metafield = useMetafield({
    namespace: "custom",
    key: "care_instructions",
    // Metafield must be exposed in extension's toml:
    // [[extensions.metafields]]
    // namespace = "custom"
    // key = "care_instructions"
  });

  return metafield ? <Text>{metafield.value as string}</Text> : null;
}
```

### 5. Session Token for Authenticated API Calls
```tsx
import { useSessionToken } from "@shopify/ui-extensions-react/checkout";

function AuthenticatedFetch() {
  const sessionToken = useSessionToken();

  const fetchData = async () => {
    const token = await sessionToken.get();
    const res = await fetch("https://your-app.com/api/endpoint", {
      headers: { Authorization: `Bearer ${token}` },
    });
  };
}
```

## Available UI Components

Checkout extensions use Shopify's own component library — not standard HTML or Polaris. Key components:

**Layout**: `BlockStack`, `InlineStack`, `Grid`, `View`, `Divider`
**Typography**: `Text`, `Heading`
**Input**: `TextField`, `Select`, `Checkbox`, `ChoiceList`, `DatePicker`
**Actions**: `Button`, `Link`
**Feedback**: `Banner`, `Badge`, `SkeletonText`
**Media**: `Image`, `Icon`, `ProductThumbnail`

> All components accept `padding`, `blockAlignment`, `inlineAlignment` props. Use `border="base"` and `cornerRadius="base"` for cards.

## Extension Configuration (toml) — Key Fields

```toml
[[extensions.metafields]]
namespace = "custom"
key = "your_metafield_key"

[extensions.capabilities]
network_access = true          # Required for fetch() calls
block_progress = true          # Required for useBuyerJourneyIntercept
api_access = true              # Access Storefront API

[[extensions.settings.fields]]
key = "custom_message"
type = "single_line_text_field"
name = "Custom Message"
```

## Development Workflow

```bash
# Start dev server (connects to store via Shopify CLI)
shopify app dev

# Or just the extension
shopify app generate extension  # scaffold new extension
shopify extension dev           # dev a single extension

# Deploy
shopify app deploy
```

## Debugging Tips

- Extensions run in a **sandboxed Worker** — no `window`, no `document`, no `localStorage`
- Console logs appear in the browser DevTools under the extension Worker
- Use `shopify app dev --store=your-store.myshopify.com` to test against a real store
- Checkout editor (Customize > Checkout) is required to place `block.render` targets
- For checkout editor placement, ensure `type = "ui_extension"` in toml (not `checkout_ui_extension`)

## Common Errors

| Error | Fix |
|---|---|
| `Cannot use DOM APIs` | You're using browser APIs not available in extensions — remove them |
| Extension not appearing | Check target name is valid; confirm extension is added in checkout editor |
| `network_access` error | Add `network_access = true` in `[extensions.capabilities]` |
| Metafield undefined | Declare it under `[[extensions.metafields]]` in toml |
| `block_progress` blocked | Requires `block_progress = true` capability |

## References

- [Checkout UI Extensions Overview](https://shopify.dev/docs/api/checkout-ui-extensions)
- [Component Reference](https://shopify.dev/docs/api/checkout-ui-extensions/components)
- [Available APIs](https://shopify.dev/docs/api/checkout-ui-extensions/apis)
- [Extension Targets](https://shopify.dev/docs/api/checkout-ui-extensions/targets)
