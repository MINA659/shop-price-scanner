# Shop price scanner

A self-service price check for independent pharmacies. A QR code poster in the shop opens a web page on the shopper's phone. The page uses the camera to read a product barcode and shows the name and price, so shoppers don't need to ask at the counter. No app is needed.

## The idea

- **Saves counter time.** Shoppers check prices themselves.
- **Prices stay current.** The price list comes straight from the pharmacy EPOS (ATL or similar) as a CSV export, updated daily, so shelf and till prices match.
- **Safe by design.** Only GSL items, perfumes and creams are listed. POM and P medicines are never shown; scanning one says "please ask at the counter".
- **B2B potential.** Start in our own shop. Most UK independents run the same few EPOS systems, so it could be offered to other pharmacies as a monthly subscription.

## Files

| File | What it is |
|---|---|
| `index.html` | Shopper page: camera barcode scanner, photo fallback, type-the-number fallback |
| `prices.json` | Price list the scanner reads (sample data for now) |
| `admin.html` | Staff only: load the EPOS CSV, map columns, filter, save `prices.json`, print the QR poster |
| `sample-epos-export.csv` | Example export format (sample products, made-up in-store barcodes) |

## Filtering rules

1. Legal status POM or P (or "Pharmacy", "Prescription") → always hidden.
2. Legal status GSL → shown.
3. No status → shown only if department or name contains perfume, fragrance, EDT, EDP, aftershave, cream, lotion, moisturiser or skincare (editable in `admin.html`).
4. Rows with no barcode, name or price are skipped.

## Setup

1. Host `index.html` and `prices.json` on any https site (camera needs https). Free options: GitHub Pages or Netlify Drop.
2. Open `admin.html`, enter the scanner address, print the A4 QR poster.
3. Daily: export from EPOS → `admin.html` → Save `prices.json` → replace it on the site.

## Next steps

- Match the column mapping to a real ATL export.
- Automatic nightly sync from the EPOS instead of a manual upload.
- Multi-shop version for other pharmacies.
