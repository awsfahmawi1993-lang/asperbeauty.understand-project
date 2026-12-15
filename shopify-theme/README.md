# Asper Beauty Shopify theme

This is a native Shopify Online Store 2.0 theme scaffold using Dawn's JSON-template and section model. It reads products and product images directly from Shopify, so products imported into the store appear in the product and collection templates without a separate frontend sync.

## Upload the products

The prepared Shopify product CSV is `../Orgnized Products/shopify-import.csv`. It contains 4,312 rows across 4,282 product handles, and every row has an image URL. Import it from **Shopify admin → Products → Import**. Review the import preview and inventory values before confirming; importing products changes the live catalog.

## Preview and publish the theme

Install the Shopify CLI, then run:

```sh
shopify theme check --path shopify-theme
shopify theme dev --path shopify-theme
```

Once reviewed in the preview, upload it as an unpublished theme:

```sh
shopify theme push --path shopify-theme --unpublished
```

Set the hero image, navigation menus, and featured collection in the theme editor before publishing. The public storefront URL supplied for this project could not be reached from the development environment, so this theme follows the Asper palette already present in the repository rather than claiming a pixel-exact copy of the live store.
