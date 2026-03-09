---
name: hydrogen-feature-development
description: Build features, routes, components, and data-fetching logic for Shopify Hydrogen (Remix-based) storefronts. Use this skill whenever the user is working on a Hydrogen project — including custom routes, Storefront API queries, cart functionality, product pages, collections, search, customer accounts, metafields, predictive search, or server-side rendering patterns. Trigger for any mention of Hydrogen, @shopify/hydrogen, Remix loaders/actions in a Shopify context, Storefront API GraphQL, or headless Shopify frontend development.
---

# Hydrogen Feature Development

Shopify Hydrogen is the official React framework for headless Shopify storefronts. It's built on **Remix** with Shopify-specific primitives layered on top.

## Project Structure

```
app/
├── root.tsx                  # Root layout, global providers
├── entry.client.tsx
├── entry.server.tsx
├── routes/
│   ├── _index.tsx            # Homepage
│   ├── products.$handle.tsx  # Product detail page
│   ├── collections.$handle.tsx
│   ├── cart.tsx
│   └── api.predictive-search.tsx
├── components/
│   ├── Layout.tsx
│   ├── Header.tsx
│   └── ProductCard.tsx
├── lib/
│   ├── fragments.ts          # Reusable GraphQL fragments
│   └── utils.ts
└── styles/
    └── app.css
```

## Core Concepts

### The Storefront Client
Hydrogen injects `storefront` into every loader/action via `context`:

```tsx
// In a loader
export async function loader({ context }: LoaderFunctionArgs) {
  const { storefront } = context;
  const data = await storefront.query(MY_QUERY, {
    variables: { handle: "my-product" },
  });
  return json(data);
}
```

### Server vs Client Components
- **Loaders** run server-side — fetch data here
- **Components** default to client — use `useLoaderData()` to consume
- Server components (`.server.tsx`) are deprecated in Hydrogen 2 (Remix-based)

---

## Common Feature Patterns

### 1. Product Detail Page

```tsx
// app/routes/products.$handle.tsx
import { useLoaderData } from "@remix-run/react";
import { json, type LoaderFunctionArgs } from "@shopify/remix-oxygen";
import { Image, Money, VariantSelector, AddToCartButton } from "@shopify/hydrogen";

export async function loader({ params, context }: LoaderFunctionArgs) {
  const { storefront } = context;
  const { product } = await storefront.query(PRODUCT_QUERY, {
    variables: { handle: params.handle! },
  });
  if (!product) throw new Response("Not found", { status: 404 });
  return json({ product });
}

export default function Product() {
  const { product } = useLoaderData<typeof loader>();
  const { selectedVariant } = product;

  return (
    <div>
      <Image data={selectedVariant.image} />
      <h1>{product.title}</h1>
      <Money data={selectedVariant.price} />
      <VariantSelector handle={product.handle} options={product.options}>
        {({ option }) => (
          <div key={option.name}>
            {option.values.map(({ value, isAvailable, to, isActive }) => (
              <Link key={value} to={to} prefetch="intent"
                style={{ opacity: isAvailable ? 1 : 0.3, fontWeight: isActive ? "bold" : "normal" }}>
                {value}
              </Link>
            ))}
          </div>
        )}
      </VariantSelector>
      <AddToCartButton variantId={selectedVariant.id}>Add to Cart</AddToCartButton>
    </div>
  );
}

const PRODUCT_QUERY = `#graphql
  query Product($handle: String!) {
    product(handle: $handle) {
      id title descriptionHtml
      options { name values }
      selectedVariant: variantBySelectedOptions(selectedOptions: $selectedOptions) {
        id availableForSale
        price { amount currencyCode }
        image { url altText width height }
      }
    }
  }
`;
```

### 2. Cart Actions

```tsx
// app/routes/cart.tsx
import { json, type ActionFunctionArgs } from "@shopify/remix-oxygen";
import { CartForm } from "@shopify/hydrogen";

export async function action({ request, context }: ActionFunctionArgs) {
  const { cart } = context;
  const formData = await request.formData();
  const { action, inputs } = CartForm.getFormInput(formData);

  let result;
  switch (action) {
    case CartForm.ACTIONS.LinesAdd:
      result = await cart.addLines(inputs.lines);
      break;
    case CartForm.ACTIONS.LinesUpdate:
      result = await cart.updateLines(inputs.lines);
      break;
    case CartForm.ACTIONS.LinesRemove:
      result = await cart.removeLines(inputs.lineIds);
      break;
    case CartForm.ACTIONS.DiscountCodesUpdate:
      result = await cart.updateDiscountCodes(inputs.discountCodes);
      break;
  }

  const headers = cart.setCartId(result.cart.id);
  return json(result, { headers });
}

// Add to cart button component
function AddToCart({ variantId }: { variantId: string }) {
  return (
    <CartForm route="/cart" action={CartForm.ACTIONS.LinesAdd}
      inputs={{ lines: [{ merchandiseId: variantId, quantity: 1 }] }}>
      <button type="submit">Add to Cart</button>
    </CartForm>
  );
}
```

### 3. Predictive Search API Route

```tsx
// app/routes/api.predictive-search.tsx
import { json, type LoaderFunctionArgs } from "@shopify/remix-oxygen";

export async function loader({ request, context }: LoaderFunctionArgs) {
  const { storefront } = context;
  const url = new URL(request.url);
  const query = url.searchParams.get("q") || "";

  if (!query) return json({ results: [] });

  const { predictiveSearch } = await storefront.query(PREDICTIVE_SEARCH_QUERY, {
    variables: { query, limit: 5 },
  });

  return json({ results: predictiveSearch });
}

const PREDICTIVE_SEARCH_QUERY = `#graphql
  query PredictiveSearch($query: String!, $limit: Int!) {
    predictiveSearch(query: $query, limit: $limit, types: [PRODUCT, COLLECTION]) {
      products { id title handle featuredImage { url } }
      collections { id title handle }
    }
  }
`;
```

### 4. Metafield Access

```tsx
// In your product query — request metafields explicitly
const PRODUCT_WITH_META_QUERY = `#graphql
  query ProductMeta($handle: String!) {
    product(handle: $handle) {
      id title
      care_instructions: metafield(namespace: "custom", key: "care_instructions") {
        value type
      }
      size_guide: metafield(namespace: "custom", key: "size_guide") {
        reference { ... on MediaImage { image { url } } }
      }
    }
  }
`;
```

### 5. Customer Account — Fetching Orders

```tsx
// app/routes/account.orders.tsx
import { json, type LoaderFunctionArgs } from "@shopify/remix-oxygen";

export async function loader({ context }: LoaderFunctionArgs) {
  const { customerAccount } = context;
  const { data } = await customerAccount.query(CUSTOMER_ORDERS_QUERY);
  return json({ orders: data.customer.orders });
}

const CUSTOMER_ORDERS_QUERY = `#graphql
  query CustomerOrders {
    customer {
      orders(first: 10, sortKey: PROCESSED_AT, reverse: true) {
        nodes {
          id name processedAt
          financialStatus fulfillmentStatus
          totalPrice { amount currencyCode }
        }
      }
    }
  }
`;
```

### 6. SEO Meta Tags

```tsx
import { getSeoMeta } from "@shopify/hydrogen";

export const meta = ({ data }: MetaArgs<typeof loader>) => {
  return getSeoMeta({
    title: data.product.title,
    description: data.product.descriptionHtml.replace(/<[^>]+>/g, "").slice(0, 155),
    media: data.product.selectedVariant?.image,
  });
};
```

## Environment & Configuration

```ts
// server.ts — storefront client setup
const storefront = createStorefrontClient({
  publicStorefrontToken: env.PUBLIC_STOREFRONT_API_TOKEN,
  storeDomain: env.PUBLIC_STORE_DOMAIN,
  storefrontApiVersion: "2024-07",
});
```

Key env vars:
```
PUBLIC_STORE_DOMAIN=your-store.myshopify.com
PUBLIC_STOREFRONT_API_TOKEN=xxx
SESSION_SECRET=xxx
```

## Performance Patterns

- Use `defer()` + `<Await>` for non-critical data (recommendations, reviews)
- Use `storefront.query` with `cache: storefront.CacheShort()` for frequently updated data
- Use `storefront.CacheLong()` for stable data (navigation, static collections)

```tsx
// Deferred loading
export async function loader({ context }: LoaderFunctionArgs) {
  const criticalData = await context.storefront.query(CRITICAL_QUERY);
  const deferredData = context.storefront.query(RECOMMENDED_QUERY); // NOT awaited

  return defer({ criticalData, deferredData });
}
```

## Debugging Tips

- `shopify hydrogen dev` starts the dev server with HMR
- Check `context.storefront` is correctly typed — import types from `@shopify/remix-oxygen`
- GraphQL errors surface as `storefront.query` rejections — wrap in try/catch
- Cart ID is stored in a cookie — use `context.cart.getCartId()` to debug cart issues
- Use `HYDROGEN_LOG_LEVEL=debug` for verbose Storefront API logging

## References

- [Hydrogen Docs](https://shopify.dev/docs/custom-storefronts/hydrogen)
- [Storefront API Reference](https://shopify.dev/docs/api/storefront)
- [Hydrogen GitHub](https://github.com/Shopify/hydrogen)
- [Remix Docs](https://remix.run/docs)
