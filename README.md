# testname — local storefront demo

A static, English-language PC component catalogue that directs visitors to Amazon UK. It was built as a local demo, without a server, customer accounts, live stock, prices, or affiliate integration.

## Open it

Double-click `index.html`, or open it in any modern browser.

## Included

- Home page with category shelves
- Catalogue with search, category, brand and budget filters
- PC Builder with budget-based demo recommendations
- Light/dark mode, three accent colours and two card styles (saved in the browser)
- Local, session-only admin demo — username `admin`, password `admin`
- 60 selected components and accessories; product data supports direct, non-affiliate Amazon UK product URLs (the Corsair FRAME 4000D is configured as the first exact link)
- Category guides that explain component types and the practical differences between them

## Important demo limits

- Product images are reference photography from Unsplash, not official manufacturer images.
- Product model names and budget estimates are demo data. No price is displayed.
- Amazon availability is intentionally labelled `Availability not checked`. An official Amazon integration needs a qualifying Amazon Associates UK / Creators API setup.
- Admin changes and authentication are not saved after a refresh. Do not publish this version with the demonstration credentials.

## Next upgrades

1. Replace the demo image URLs and remaining Amazon search fallbacks with verified product-specific manufacturer assets and direct Amazon UK URLs/ASINs.
2. Add a backend and real authentication before enabling customer accounts or favourites.
3. Add an approved Amazon Creators API integration if live offer availability is required.
