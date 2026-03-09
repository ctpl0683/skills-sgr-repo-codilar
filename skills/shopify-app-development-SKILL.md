---
name: shopify-app-development
description: Develop embedded Shopify apps using Remix and Polaris. Use this skill whenever the user is building or modifying a Shopify app — including OAuth/session setup, Admin API queries, webhooks, app extensions, embedded UI with App Bridge and Polaris, billing API, app proxy, or deployment. Trigger for tasks involving @shopify/shopify-app-remix, @shopify/polaris, App Bridge, Admin GraphQL API, Shopify Partner dashboard, or any mention of building a Shopify app, embedded app, or custom admin feature.
---

# Shopify App Development

## Purpose
Develop embedded Shopify apps using **Remix** (via `@shopify/shopify-app-remix`) and **Polaris** for the admin UI.

## Tech Stack
- **Framework**: Remix (via Shopify App template)
- **Auth**: Shopify OAuth + session tokens (handled by `@shopify/shopify-app-remix`)
- **Admin UI**: Polaris + App Bridge
- **API**: Admin GraphQL API (via `admin.graphql()`)
- **DB**: Prisma + SQLite (dev) / PostgreSQL (prod) for session storage

---

## Project Structure

```
my-shopify-app/
├── app/
│   ├── routes/
│   │   ├── app._index.tsx          # Main embedded page
│   │   ├── app.products.tsx        # Sub-page
│   │   ├── auth.$.tsx              # OAuth callback (auto-handled)
│   │   └── webhooks.tsx            # Webhook receiver
│   ├── shopify.server.ts           # Shopify app config
│   └── db.server.ts                # Prisma client
├── prisma/
│   └── schema.prisma
├── extensions/                     # App extensions (UI, functions, etc.)
└── shopify.app.toml               # App config
```

---

## App Configuration

### shopify.server.ts
```typescript
import "@shopify/shopify-app-remix/adapters/node";
import {
  ApiVersion,
  AppDistribution,
  shopifyApp,
} from "@shopify/shopify-app-remix/server";
import { PrismaSessionStorage } from "@shopify/shopify-app-session-storage-prisma";
import { prisma } from "./db.server";

const shopify = shopifyApp({
  apiKey: process.env.SHOPIFY_API_KEY,
  apiSecretKey: process.env.SHOPIFY_API_SECRET || "",
  apiVersion: ApiVersion.October24,
  scopes: process.env.SCOPES?.split(","),
  appUrl: process.env.SHOPIFY_APP_URL || "",
  distribution: AppDistribution.AppStore,
  sessionStorage: new PrismaSessionStorage(prisma),
  future: {
    unstable_newEmbeddedAuthStrategy: true,
  },
});

export default shopify;
export const apiVersion = ApiVersion.October24;
export const addDocumentResponseHeaders = shopify.addDocumentResponseHeaders;
export const authenticate = shopify.authenticate;
export const unauthenticated = shopify.unauthenticated;
export const login = shopify.login;
export const registerWebhooks = shopify.registerWebhooks;
export const sessionStorage = shopify.sessionStorage;
```

---

## Route Patterns

### Embedded Page with Admin API Query
```typescript
// app/routes/app._index.tsx
import { useLoaderData } from "@remix-run/react";
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { authenticate } from "../shopify.server";
import { Page, Layout, Card, DataTable } from "@shopify/polaris";

export async function loader({ request }: LoaderFunctionArgs) {
  const { admin } = await authenticate.admin(request);

  const response = await admin.graphql(`
    #graphql
    query GetProducts($first: Int!) {
      products(first: $first) {
        nodes {
          id title status
          variants(first: 1) {
            nodes { price }
          }
        }
      }
    }
  `, { variables: { first: 10 } });

  const { data } = await response.json();
  return json({ products: data.products.nodes });
}

export default function Index() {
  const { products } = useLoaderData<typeof loader>();

  const rows = products.map((p) => [
    p.title,
    p.status,
    `$${p.variants.nodes[0]?.price ?? "—"}`,
  ]);

  return (
    <Page title="Products">
      <Layout>
        <Layout.Section>
          <Card>
            <DataTable
              columnContentTypes={["text", "text", "numeric"]}
              headings={["Product", "Status", "Price"]}
              rows={rows}
            />
          </Card>
        </Layout.Section>
      </Layout>
    </Page>
  );
}
```

### Action — Mutate via Admin API
```typescript
export async function action({ request }: ActionFunctionArgs) {
  const { admin } = await authenticate.admin(request);
  const formData = await request.formData();
  const productId = formData.get("productId") as string;

  const response = await admin.graphql(`
    #graphql
    mutation UpdateProductStatus($id: ID!, $status: ProductStatus!) {
      productUpdate(input: { id: $id, status: $status }) {
        product { id status }
        userErrors { field message }
      }
    }
  `, {
    variables: { id: productId, status: "DRAFT" },
  });

  const { data } = await response.json();

  if (data.productUpdate.userErrors.length > 0) {
    return json({ errors: data.productUpdate.userErrors }, { status: 422 });
  }

  return json({ success: true });
}
```

---

## Webhook Handling

### Register Webhooks (shopify.app.toml)
```toml
[[webhooks.subscriptions]]
topics = ["orders/create", "products/update"]
uri = "/webhooks"
```

### Webhook Route
```typescript
// app/routes/webhooks.tsx
import { ActionFunctionArgs } from "@remix-run/node";
import { authenticate } from "../shopify.server";

export async function action({ request }: ActionFunctionArgs) {
  const { topic, shop, payload } = await authenticate.webhook(request);

  switch (topic) {
    case "ORDERS_CREATE":
      // Handle new order
      console.log(`New order in ${shop}:`, payload.id);
      break;
    case "APP_UNINSTALLED":
      // Clean up session
      await prisma.session.deleteMany({ where: { shop } });
      break;
    default:
      throw new Response("Unknown topic", { status: 404 });
  }

  return new Response(null, { status: 200 });
}
```

---

## Polaris UI Patterns

### Form with Loading State
```tsx
import {
  Page, Card, FormLayout, TextField, Button, Banner
} from "@shopify/polaris";
import { useState } from "react";
import { useFetcher } from "@remix-run/react";

export default function SettingsPage() {
  const fetcher = useFetcher();
  const [value, setValue] = useState("");
  const isLoading = fetcher.state !== "idle";

  return (
    <Page title="Settings">
      <Card>
        <fetcher.Form method="post">
          <FormLayout>
            <TextField
              label="Custom message"
              value={value}
              onChange={setValue}
              name="message"
              autoComplete="off"
            />
            <Button submit loading={isLoading} variant="primary">
              Save
            </Button>
          </FormLayout>
        </fetcher.Form>
        {fetcher.data?.success && (
          <Banner tone="success">Saved successfully!</Banner>
        )}
      </Card>
    </Page>
  );
}
```

### Resource List with Pagination
```tsx
import { ResourceList, ResourceItem, Avatar, Pagination } from "@shopify/polaris";

function ProductList({ products, pagination }) {
  return (
    <>
      <ResourceList
        resourceName={{ singular: "product", plural: "products" }}
        items={products}
        renderItem={(product) => (
          <ResourceItem
            id={product.id}
            media={<Avatar customer name={product.title} />}
            onClick={() => console.log(product.id)}
          >
            <h3>{product.title}</h3>
            <p>{product.status}</p>
          </ResourceItem>
        )}
      />
      <Pagination
        hasPrevious={pagination.hasPreviousPage}
        hasNext={pagination.hasNextPage}
        onPrevious={() => {/* handle */}}
        onNext={() => {/* handle */}}
      />
    </>
  );
}
```

---

## Billing API

```typescript
// Request a subscription
import { BillingInterval } from "@shopify/shopify-app-remix/server";

export async function loader({ request }: LoaderFunctionArgs) {
  const { billing } = await authenticate.admin(request);

  await billing.require({
    plans: ["Basic Plan"],
    onFailure: async () => billing.request({
      plan: "Basic Plan",
      isTest: true,
      returnUrl: "https://your-app.com/app",
    }),
  });

  return json({});
}

// In shopify.server.ts — define plans
const shopify = shopifyApp({
  // ...
  billing: {
    "Basic Plan": {
      amount: 9.99,
      currencyCode: "USD",
      interval: BillingInterval.Every30Days,
    },
  },
});
```

---

## App Proxy

App proxy routes requests from `your-store.myshopify.com/apps/my-app/...` through to your app server with HMAC verification.

```typescript
// app/routes/app-proxy.tsx
export async function loader({ request }: LoaderFunctionArgs) {
  const { storefront } = await authenticate.public.appProxy(request);

  // Use storefront API to fetch data
  const { product } = await storefront.query(`
    query { product(id: "gid://shopify/Product/123") { title } }
  `);

  return json({ product });
}
```

Configure in `shopify.app.toml`:
```toml
[app_proxy]
url = "https://your-app.com/app-proxy"
subpath = "my-app"
prefix = "apps"
```

---

## Environment Variables

```env
SHOPIFY_API_KEY=your-api-key
SHOPIFY_API_SECRET=your-api-secret
SHOPIFY_APP_URL=https://your-app.com
SCOPES=read_products,write_products,read_orders
DATABASE_URL=file:./dev.db
```

---

## CLI Commands

```bash
# Create a new app
npm create @shopify/app@latest

# Start dev server (with tunnel)
shopify app dev

# Deploy app
shopify app deploy

# Generate an extension
shopify app generate extension

# Open the Shopify Partner dashboard
shopify app open
```

---

## Common Errors

| Error | Fix |
|---|---|
| `No session found` | User hasn't installed app — redirect to OAuth flow |
| `Unauthorized` on GraphQL | Check API scopes in `shopify.app.toml` match required permissions |
| `CORS error` on app proxy | Ensure `authenticate.public.appProxy` is used, not `authenticate.admin` |
| Webhook 401 | Webhook HMAC validation failed — verify endpoint path matches toml |
| App not embedding | Check `shopify.addDocumentResponseHeaders` is called in `root.tsx` |

## References

- [Shopify App Remix Docs](https://shopify.dev/docs/api/shopify-app-remix)
- [Polaris Components](https://polaris.shopify.com/components)
- [Admin GraphQL API](https://shopify.dev/docs/api/admin-graphql)
- [App Bridge](https://shopify.dev/docs/api/app-bridge-library)
- [Billing API](https://shopify.dev/docs/apps/billing)
