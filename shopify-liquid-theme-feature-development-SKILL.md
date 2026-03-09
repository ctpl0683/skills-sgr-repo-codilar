---
name: shopify-liquid-theme-feature-development
description: Build, customize, and debug features in Shopify Liquid themes — including Online Store 2.0 sections, blocks, snippets, schema settings, metafields, filters, tags, Ajax API, and theme architecture. Use this skill whenever the user is working in a Shopify Liquid theme — including building new sections, dynamic source annotations, product/collection/cart templates, predictive search, custom filters, free gifts, section groups, or any Liquid/JSON template work. Trigger for tasks involving .liquid files, theme.liquid, sections/*.liquid, snippets/*.liquid, schema JSON, Dawn, Prestige, or any Shopify Online Store 2.0 theme customization.
---

# Liquid Theme Feature Development

Shopify Liquid themes use a templating language (Liquid) combined with JSON templates and a section/block system for the Online Store 2.0 editor.

## Theme File Structure

```
theme/
├── layout/
│   └── theme.liquid           # Master layout wrapping all pages
├── templates/
│   ├── index.json             # Homepage (OS2.0 — references sections)
│   ├── product.json           # Product page
│   ├── collection.json
│   └── cart.liquid            # Cart (can be .liquid or .json)
├── sections/
│   └── my-section.liquid      # Editable sections (include {% schema %})
├── snippets/
│   └── card-product.liquid    # Reusable partials (no schema)
├── assets/
│   └── custom.js
└── config/
    └── settings_schema.json   # Global theme settings
```

## Liquid Fundamentals

### Variables & Filters
```liquid
{{ product.title | upcase }}
{{ product.price | money }}
{{ product.price | money_with_currency }}
{{ article.published_at | date: "%B %d, %Y" }}
{{ product.description | strip_html | truncate: 150 }}
{{ image | image_url: width: 600 | image_tag: loading: 'lazy', alt: product.title }}
```

### Control Flow
```liquid
{% if product.available %}
  <button>Add to Cart</button>
{% elsif product.variants.first.inventory_quantity <= 0 %}
  <p>Sold Out</p>
{% else %}
  <p>Coming Soon</p>
{% endif %}

{% for variant in product.variants %}
  {{ variant.title }} — {{ variant.price | money }}
{% endfor %}

{% unless customer %}
  <a href="/account/login">Log in</a>
{% endunless %}
```

### Assignments & Capture
```liquid
{% assign sale_percentage = product.compare_at_price | minus: product.price | times: 100 | divided_by: product.compare_at_price %}

{% capture button_label %}
  {% if product.available %}Add to Cart{% else %}Sold Out{% endif %}
{% endcapture %}
<button>{{ button_label }}</button>
```

---

## Section Architecture (OS 2.0)

### Section with Full Schema
```liquid
{%- liquid
  assign heading = section.settings.heading
  assign bg_color = section.settings.background_color
-%}

<section id="section-{{ section.id }}" style="background: {{ bg_color }}">
  {% if heading != blank %}
    <h2>{{ heading }}</h2>
  {% endif %}

  <div class="blocks-grid">
    {%- for block in section.blocks -%}
      {%- case block.type -%}
        {%- when 'feature_card' -%}
          {% render 'feature-card', block: block %}
        {%- when 'testimonial' -%}
          <blockquote {{ block.shopify_attributes }}>
            {{ block.settings.quote }}
            <cite>— {{ block.settings.author }}</cite>
          </blockquote>
      {%- endcase -%}
    {%- endfor -%}
  </div>
</section>

{% schema %}
{
  "name": "Feature Section",
  "tag": "section",
  "class": "feature-section",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Features" },
    { "type": "color", "id": "background_color", "label": "Background", "default": "#ffffff" },
    {
      "type": "collection",
      "id": "featured_collection",
      "label": "Collection"
    }
  ],
  "blocks": [
    {
      "type": "feature_card",
      "name": "Feature Card",
      "settings": [
        { "type": "image_picker", "id": "image", "label": "Image" },
        { "type": "text", "id": "title", "label": "Title" },
        { "type": "richtext", "id": "body", "label": "Description" }
      ]
    },
    {
      "type": "testimonial",
      "name": "Testimonial",
      "settings": [
        { "type": "textarea", "id": "quote", "label": "Quote" },
        { "type": "text", "id": "author", "label": "Author" }
      ]
    }
  ],
  "presets": [
    {
      "name": "Feature Section",
      "blocks": [{ "type": "feature_card" }]
    }
  ]
}
{% endschema %}
```

---

## Metafields in Liquid

```liquid
{# Product metafield — simple value #}
{{ product.metafields.custom.care_instructions.value }}

{# Metafield reference — file/image #}
{%- assign care_image = product.metafields.custom.care_guide.value -%}
{{ care_image | image_url: width: 400 | image_tag }}

{# Metaobject reference #}
{%- assign faq = product.metafields.custom.faq.value -%}
<h3>{{ faq.fields.question.value }}</h3>
<p>{{ faq.fields.answer.value }}</p>

{# List metafield #}
{%- for tag in product.metafields.custom.highlights.value -%}
  <li>{{ tag }}</li>
{%- endfor -%}
```

---

## Ajax API Patterns

### Add to Cart (Fetch)
```javascript
async function addToCart(variantId, quantity = 1) {
  const res = await fetch("/cart/add.js", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ id: variantId, quantity }),
  });
  const data = await res.json();
  return data;
}
```

### Update Cart Line
```javascript
async function updateCartLine(lineKey, quantity) {
  const res = await fetch("/cart/change.js", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ id: lineKey, quantity }),
  });
  return res.json();
}
```

### Fetch Cart
```javascript
const cart = await fetch("/cart.js").then(r => r.json());
console.log(cart.items, cart.total_price);
```

### Predictive Search
```javascript
async function predictiveSearch(query) {
  const url = `/search/suggest.json?q=${encodeURIComponent(query)}&resources[type]=product,collection&resources[limit]=5`;
  const { resources } = await fetch(url).then(r => r.json());
  return resources.results;
}
```

---

## Common Feature Implementations

### Free Gift — Auto-Add by Cart Threshold
```liquid
{# In cart.liquid or cart-drawer snippet #}
{%- assign gift_variant_id = 1234567890 -%}
{%- assign threshold = 10000 -%} {# $100.00 in cents #}
{%- assign has_gift = false -%}
{%- for item in cart.items -%}
  {%- if item.variant_id == gift_variant_id -%}{%- assign has_gift = true -%}{%- endif -%}
{%- endfor -%}

<div data-free-gift
  data-threshold="{{ threshold }}"
  data-variant="{{ gift_variant_id }}"
  data-has-gift="{{ has_gift }}">
  {% if cart.total_price < threshold %}
    <p>Spend {{ threshold | minus: cart.total_price | money }} more for a free gift!</p>
  {% else %}
    <p>🎁 You've unlocked a free gift!</p>
  {% endif %}
</div>
```

```javascript
// Auto-add or remove gift based on cart total
async function syncFreeGift() {
  const el = document.querySelector("[data-free-gift]");
  if (!el) return;

  const { threshold, variant, hasGift } = el.dataset;
  const cart = await fetch("/cart.js").then(r => r.json());
  const qualified = cart.total_price >= parseInt(threshold);
  const giftInCart = cart.items.some(i => i.variant_id === parseInt(variant));

  if (qualified && !giftInCart) {
    await fetch("/cart/add.js", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id: parseInt(variant), quantity: 1, properties: { _gift: "true" } }),
    });
    location.reload();
  } else if (!qualified && giftInCart) {
    const item = cart.items.find(i => i.variant_id === parseInt(variant));
    await fetch("/cart/change.js", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ id: item.key, quantity: 0 }),
    });
    location.reload();
  }
}
```

### Custom Variant Selector with JS
```liquid
<select name="id" data-variant-selector>
  {%- for variant in product.variants -%}
    <option value="{{ variant.id }}"
      {% if variant == product.selected_or_first_available_variant %}selected{% endif %}
      {% unless variant.available %}disabled{% endunless %}>
      {{ variant.title }} — {{ variant.price | money }}
    </option>
  {%- endfor -%}
</select>
```

---

## Schema Setting Types Reference

| Type | Usage |
|---|---|
| `text` | Single-line string |
| `textarea` | Multi-line string |
| `richtext` | HTML richtext editor |
| `image_picker` | Returns image object |
| `video` | Shopify-hosted video |
| `color` | Hex color |
| `color_scheme` | Theme color scheme |
| `font_picker` | System/Google font |
| `collection` | Collection handle/object |
| `product` | Product object |
| `blog` | Blog object |
| `page` | Page object |
| `link_list` | Navigation menu |
| `url` | URL string |
| `range` | Slider with min/max/step |
| `select` | Dropdown with options array |
| `checkbox` | Boolean |
| `number` | Integer |
| `header` | Visual divider (no value) |
| `paragraph` | Informational text (no value) |

---

## Debugging Tips

- Use `{{ variable | json }}` to inspect object structure
- Enable **Preview** in the theme editor to test section settings
- Check **Shopify CLI** logs: `shopify theme dev --store=your-store`
- For Ajax errors, check Network tab — `/cart/add.js` returns 422 with `description` on error
- `{{ content_for_header }}` and `{{ content_for_layout }}` are required in `theme.liquid`

## References

- [Liquid Reference](https://shopify.dev/docs/api/liquid)
- [Theme Architecture](https://shopify.dev/docs/themes/architecture)
- [Section Schema](https://shopify.dev/docs/themes/architecture/sections/section-schema)
- [Ajax API](https://shopify.dev/docs/api/ajax)
- [Metafields in Themes](https://shopify.dev/docs/themes/metafields)
