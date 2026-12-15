# Asper Beauty Shopify theme

This theme is based on Shopify Dawn 16.2.0 at upstream commit `ff017e5`. Dawn's upstream license and full theme structure are included. Asper defaults add the store's burgundy, ivory, and gold palette, logo, hero artwork, announcement, and storefront copy while keeping Dawn's native sections, product forms, search, cart drawer, collection filters, and responsive behavior.

Products and product images are served by Shopify. The home page's featured collection defaults to **All products**, so the imported catalog can appear without a manual collection assignment.

## Import the catalog

The prepared Shopify product CSV is `../Orgnized Products/shopify-import.csv`. It contains 4,312 rows across 4,282 product handles; every row includes an image URL. In Shopify admin, choose **Products > Import**, upload the CSV, and review the preview and inventory values before confirming. This changes the live product catalog.

## Preview and publish

Install the Shopify CLI and authenticate to the store, then run:

```sh
shopify theme check --path shopify-theme
shopify theme dev --path shopify-theme
```

Upload as an unpublished theme after reviewing the preview:

```sh
shopify theme push --path shopify-theme --unpublished
```

The logo and hero use local Asper assets by default; the Dawn theme editor can replace them. Connect the store's main menu and review language, country, shipping, payment, and policy settings before publishing.
