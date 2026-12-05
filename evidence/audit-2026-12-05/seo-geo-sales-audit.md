# SEO, GEO and "why no sales" audit, 2026-12-05

Read-only audit: five parallel checks (technical SEO, GEO, funnel, traffic and channels, repo blockers). Live pages fetched with plain GETs; no cart, checkout, form or login actions. Nothing changed on the live site.

## Conclusion

No sales because almost nobody reaches the store, not because checkout is broken. Two card test orders passed on 18-19 Oct (`PROJECT-HANDBOOK.md`); none since.

| # | Cause | Evidence |
|---|---|---|
| 1 | About 2 visits a day | 64 visits in 30 days to 18 Oct, 95.95% bounce (`zero-sales-diagnosis-2026-10-18.md:13-17`) |
| 2 | Existing buyers not sent to the site | Etsy shop 8,153 sales; Pinterest, Facebook, TikTok bios point to Etsy or nowhere (`evidence/first-sale-2026-11-02/owner-unblock.md:9-15`) |
| 3 | Google barely shows the store | 17 clicks, 614 impressions, position 14.7, 1 Aug-31 Oct (`evidence/first-sale-2026-11-02/gsc-report.md:9-12`) |
| 4 | Shopping listings approved but invisible | 99/99 approved, 52 impressions, 0 clicks; 47 sweaters miss Size/Material (`evidence/first-sale-2026-11-02/merchant-center-report.md`) |
| 5 | Weak trust signals | No on-site reviews; "hand-knitted" in URLs and `llms.txt`, About page says "Is it hand-knitted? No." |
| 6 | No measurement after 18 Oct | `business-os/kpi-weekly.csv` has a header row only |

Traffic numbers are from October and early November exports. Nothing newer exists in the repo.

## Technical SEO (live, 2026-12-05)

- No crawl or index block: `robots.txt` allows the store, all 49 sitemap URLs return 200, no `noindex` on pages.
- All 7 `/shop/<category>` pages have `<link rel="canonical" href="https://www.autumnandwool.com/shop"/>`, so none can rank alone. `/shop/sweaters` has an empty meta description and the same H1 as `/shop`.
- Product `<title>` tags lack brand and search terms, e.g. `Merino Wool Raglan Cardigan`.
- hreflang is one-way: `lv.autumnandwool.com` links to `www`, `www` has no alternate tags.
- `lv.autumnandwool.com` raw HTML is English (title, H1, body). May be translated by JavaScript; not checked in a browser.
- Product JSON-LD present (Product, Offer, price, EUR, InStock). Cardigan, sweater and beanie use AggregateOffer with no `sku`. No BreadcrumbList, no AggregateRating. Organization has no `url` or `logo`.
- Heavy pages: `/shop` HTML 1,029 KB with 203 images.
- Two near-identical EUR 126 V-neck vest listings.

## GEO (AI search)

- AI crawlers are allowed. `robots.txt` lists GPTBot, ClaudeBot, Google-Extended, CCBot and others in the same group as `*`, with no `Disallow: /`. They get the same rules as every other bot.
- `llms.txt` is live and matches the repo copy. It has no prices, and product names differ from page H1s.
- Price, fibre, measurements and care are in raw HTML on the 3 product pages checked.
- Contradicting claims: slugs and `llms.txt` say "hand-knitted", "sustainable", "organic"; About says machine-knitted.
- Schema `sameAs` lists Instagram and TikTok only; the Etsy shop is not included.
- Organization name is the legal name `AUTUMN AND WOOL, SIA`.
- FAQ answers sit in collapsed `<details>`; no FAQPage markup.
- Free-shipping wording conflicts: product page "Free shipping." vs `/shipping-returns` "Free Latvia, the US & destinations shown at checkout".

## Funnel

- Made-to-order cardigans show no lead time; `/shipping-returns` excludes "Custom or made-to-order pieces".
- Turtleneck sells XS, S, M; its measurement table lists S, M, L.
- Delivery time differs: Europe 5-10 days on the site, 7-15 in Merchant Center.
- No PayPal, no payment logos on cart.
- Beanie has 11 colours, no per-colour photo proof.
- No stock text on any product page.
- Seen in HTML only, visibility not confirmed: "Added!" beside Add To Cart before a click; "No results found" on `/shop`.

## Fix order

1. Traffic: tracked bio links on all social profiles (#19, #61), category canonicals, product SEO titles, Merchant Center attributes, Google Business Profile, MailerLite (#79).
2. GEO: one truth for the knitting and sustainability claims, `llms.txt` prices and names, Etsy in `sameAs`.
3. Conversion: lead time and returns wording (#9), turtleneck sizes, PayPal (#101), test order (#108), variant photos (#105), stock count (#43).

## Not checked

- Whether ChatGPT, Perplexity or AI Overviews mention the store today.
- Current Google index count; any traffic after 2 Nov.
- Checkout and mobile layout, live.
- 19 of 22 product pages.
- Rendered (JavaScript) DOM, including the Latvian subdomain.
