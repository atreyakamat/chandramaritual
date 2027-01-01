# Chandrãma Ritual Shopify theme

Shopify theme for Chandrãma Ritual, a jewellery brand. It is built on Shopify's Horizon theme (3.2.1).

## What's in here

- A standard Shopify theme: `assets`, `blocks`, `config`, `layout`, `locales`, `sections`, `snippets` and `templates`.
- An extra page template for forms in `templates/`.
- `Stock/`: an untouched copy of the theme, kept for comparison.

## Work on it

You need the [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) and access to the store.

```bash
shopify theme dev --store <your-store>.myshopify.com
```

## Fix before uploading

`templates/index.json` and `config/settings_data.json` still contain unresolved Git merge markers (`<<<<<<<`), so neither is valid JSON. Resolve both before you push this theme to a store.
