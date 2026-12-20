# JEWOR POINT POS & Invoice Maker

## Files
- `index.html` — complete static invoice maker.

## Run locally
Open `index.html` in a modern browser. An internet connection is required for the CDN libraries and web fonts.

## Publish with GitHub Pages
1. Create/open your GitHub repository.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.

## Important configuration
The business details are inside `index.html` in `const BUSINESS = ...`. The starter product catalog is seeded automatically on first use. After publishing, use **WEBSITE PRODUCT MANAGER** in the left panel to Add, Edit, or Delete products. Changes are saved in the current browser's LocalStorage; no code editing is needed for routine catalog updates. Use Export Backup / Import Backup to protect or transfer the catalog.

## Invoice numbering and data
- The invoice counter and product catalog are stored in the current browser's LocalStorage.
- Start the next invoice using **New Invoice / Quick Reset**. PDF and PNG exports do not increment the ID, so downloading both formats does not skip a number.
- LocalStorage is browser/device-specific. It does not synchronize across devices or browsers.
- No invoice/customer history database is included, as requested.

## PDF, PNG and QR
- PDF and PNG are generated in the browser.
- Website QR is generated from the Website QR destination field.
- Upload your official bKash Merchant/Business QR image in the Payment QR Setup section. Do not use a website QR as a payment QR.
- The bKash QR upload is a preview for the current browser session; it is not permanently stored or uploaded to a server.

## Signatures
- The admin signature is a small printed text-style signature.
- The customer signature area is intentionally blank for the customer to sign on the printed invoice.

## Privacy
Customer information is processed in the browser for invoice generation. Avoid using a shared/public device, and clear browser data if you no longer want the browser to retain its invoice counter.

## Product catalog storage
- Product catalog key: `jp_product_catalog_v1`.
- Refreshing or reopening the same site in the same browser profile keeps saved catalog edits.
- LocalStorage is not shared between devices/browsers and can be erased when site data is cleared. Export a JSON backup regularly.
- Updating the starter products in source code will not overwrite an already saved LocalStorage catalog. Use Import Backup or clear the product catalog key only if you intentionally want to reseed defaults.


## Courier dropdown and customer invoice output
- Courier Service is selected from a dropdown: Courier, Steadfast, Pathao, RedX, Carrybee, or Paperfly. The courier name is not typed manually.
- Quantity +/- and Remove controls remain available in the live POS preview for editing.
- Those editing controls are automatically hidden from downloaded PNG, downloaded PDF, and printed customer invoices. They are not part of the customer's copy.
