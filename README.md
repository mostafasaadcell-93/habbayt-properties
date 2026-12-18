# Habbayt Properties — demo site

Pitch demo for **Habbayt Properties** ([@habbaytproperties](https://instagram.com/habbaytproperties)) — buy, sell or rent in Lebanon. Same engine as the Concept Properties demo, in Habbayt's own black, gold and blue.

Static HTML/CSS/JS, no build step. Open `index.html` or deploy the folder as-is.

## Structure

| Path | What |
|---|---|
| `index.html` | Views: Home, Properties, Listing, About, Contact (hash routing) |
| `assets/css/site.css` | Design: black / gold / blue, cards drawn like their Instagram posts (ribbon, specs, price tag) |
| `assets/js/data.js` | `HB_MEDIA`, `HB_LISTINGS`, `HB_CONTACT` — edit listings here |
| `assets/js/i18n.js` | Arabic dictionary + RTL toggle |
| `assets/js/site.js` | Routing, filters, listing pages, lightbox, map, WhatsApp forms, intro |
| `assets/media/` | Stock photos (WebP, with tiny blur-up placeholders) standing in for their own |
| `assets/fonts/` | Marcellus, Rubik, Montserrat, Cinzel (self-hosted) |
| `assets/img/` | Icon + OG image |

## Listings

- 5 listings read from their Instagram feed: Monteverde (rent $800), Fanar (rent $700), Choueifat (sale $165,000), Antelias (sale $210,000), Choueifat (rent $700). Sizes, bedrooms and bathrooms were read from small post images, so check them. Photos are stock stand-ins.
- 2 sample listings flagged `sample: true` (shown with a "Sample" tag): a duplex in Hazmieh and a villa in Broummana. Replace with real ones.
- A `Land` listing with `zoning: [ground %, total %]` draws the plot diagram (none in the demo data).

The footer carries a "Demo preview, not yet the official website" tag. Remove it (in `index.html`) when the site goes live for the client.

All enquiry forms open WhatsApp to +961 81 333 516 with the message pre-filled. The second number (81 333 517) is shown on the contact page and footer.
