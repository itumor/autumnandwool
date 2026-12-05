# Category page SEO draft (issue 146) — DRAFT, 2026-12-05

Owner: aw-seo-marketplace agent. Status: proposal only. Nothing applied to the live site, no commit.
Scope: the seven `/shop/...` category pages named in issue 146 (itumor/autumnandwool).
Keyword source: `business-os/seo-marketplace/2026-10-21-keyword-sheet.csv`.

## What was checked and how

- Live pages were read with WebFetch on 2026-12-05. WebFetch returns rendered text, not raw HTML, so the
  `<head>` (title tag, meta description, canonical) could not be read directly. Items marked "not readable"
  below are unverified. Nothing in those cells was guessed.
- Squarespace's JSON view (`?format=json`) was read for `/shop/sweaters` and `/shop/cardigans`. It returned the
  same `seoTitle` and `seoDescription` for both pages, and no canonical key. See section 3.
- The H1 "Wool sweaters, cardigans and accessories from Riga" was visible on all seven pages (one H1 each).
- Product counts are the product cards in the rendered text. Every page also shows a "No results found" line,
  which contradicts the cards. Re-count in the admin before publishing.
- Copy facts come only from product names and descriptions seen on those pages, plus the About page statement
  that pieces are "knitted on a manual knitting machine and finished by hand in our Riga studio". Origin and
  "handmade" wording is under review in issue 148, so no origin or yarn-origin claim is used here.

## Reviewer check of raw HTML (curl, 2026-12-05)

Verified on `/shop/sweaters`, `/shop/cardigans` and `/shop/vests`; this settles the "not readable" cells below for those pages:

- `<title>`: `<Category> — Shop wool sweaters, cardigans & accessories | Autumn & Wool`
- `<link rel="canonical" href="https://www.autumnandwool.com/shop"/>`
- `<meta name="description" content="" />` (empty on all three, not only sweaters)

Together with the shared `seoTitle` in the JSON view, this points to the categories being filtered views of the one Shop page. Whether Squarespace gives them their own SEO fields is still the owner check in section 3.

## 1a. Current state (as read on 2026-12-05)

| # | Page | Title (rendered first line; raw `<title>` not verified) | H1 (rendered) | Meta description | Canonical | Products seen |
|---|---|---|---|---|---|---|
| 1 | /shop/sweaters | "Sweaters — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable. Issue 146 says empty. JSON returns store-level text (see section 3) | Not readable. Issue 146 says `/shop` | 13 |
| 2 | /shop/cardigans | "Cardigans — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable. JSON returns store-level text | Not readable. Issue 146 says `/shop` | 4 |
| 3 | /shop/beanies--hats | "Beanies — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable | Not readable. Issue 146 says `/shop` | 1 |
| 4 | /shop/vests | "Vests — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable | Not readable. Issue 146 says `/shop` | 2 |
| 5 | /shop/sets | "Sets — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable | Not readable. Issue 146 says `/shop` | 1 |
| 6 | /shop/gift | "Gift — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable | Not readable. Issue 146 says `/shop` | 1 |
| 7 | /shop/winter-wool-gifts | "Winter Wool Gifts — Shop wool sweaters, cardigans & accessories \| Autumn & Wool" | "Wool sweaters, cardigans and accessories from Riga" | Not readable | Not readable. Issue 146 says `/shop` | 3 |

Products seen, by page:
- Sweaters (13): Oversized Wool Raglan Sweater — Beige Melange; Pure Wool Side-Slit Sweater - Camel; Pure Wool
  Side-Slit Sweater - Light Grey; Lambswool Raglan Crew Sweater - Brown; Lambswool Raglan Crew Sweater - Green;
  Women's Classic Lambswool Crew Sweater; Distressed Oversized Wool Raglan Sweater; Lightweight Merino Turtleneck,
  12 Colours; Pure Wool Stand-Collar Sweater - Beige; Pure Wool Stand-Collar Sweater - Blue; Oversized Merino
  Turtleneck — Dusty Pink Raglan; Merino Striped Oversized Sweater; Merino Wool Raglan Sweater - Dusty Pink.
- Cardigans (4): 100% Wool Long Shawl Cardigan (€145.00); Open-Front Wool Cardigan with Side Slits (€155.00);
  Long Wool Cardigan with Shawl Collar (€145.00); Merino Wool Raglan Cardigan (€160.00).
- Beanies (1): Merino Rib-Knit Beanie - Unisex (€45.00).
- Vests (2): Oversized Merino Wool V-Neck Sweater Vest (€126.00); Oversized Wool V-Neck Vest - Beige Melange (€126.00).
- Sets (1): Merino Wool Hat & Scarf Set (€110.00).
- Gift (1): Digital Gift Card for Wool Knitwear (from €25.00).
- Winter Wool Gifts (3): Merino Wool Hat & Scarf Set; Merino Rib-Knit Beanie - Unisex; Digital Gift Card for Wool
  Knitwear.

## 1b. Proposed SEO fields

Title length = body + " | Autumn & Wool" (16 characters). Meta counts include spaces and punctuation.

| # | Page | Proposed SEO title | Title chars | Proposed H1 | Proposed meta description | Meta chars | Target keyword (sheet) | Products |
|---|---|---|---|---|---|---|---|---|
| 1 | /shop/sweaters | Wool Sweaters for Women \| Autumn & Wool | 39 | Wool sweaters for women | Wool sweaters for women in raglan, side-slit, stand-collar and turtleneck styles. Check fibre and garment measurements on each product page. | 140 | "wool sweaters for women" (row 18, status "category canonical check"). Owner to confirm /shop/sweaters vs /shop | 13 |
| 2 | /shop/cardigans | Wool Cardigans, Open-Front and Long \| Autumn & Wool | 51 | Wool cardigans: open-front and long | Wool cardigans in open-front, long shawl-collar and raglan styles. Check fibre and garment measurements on each product page. | 125 | none in sheet. Cardigan PDPs hold "merino wool cardigan", "long wool cardigan women", "open front wool cardigan" (rows 5-8); not used here to avoid competing with PDPs | 4 |
| 3 | /shop/beanies--hats | Wool Beanies \| Autumn & Wool | 28 | Wool beanies | Merino rib-knit beanie in a unisex fit, with colours and fibre details on the product page. Browse all wool knitwear from Autumn & Wool. | 136 | none in sheet ("merino beanie" is PDP row 11) | 1 (thin, see section 5) |
| 4 | /shop/vests | Oversized Wool Sweater Vests \| Autumn & Wool | 44 | Wool sweater vests | Oversized V-neck wool sweater vests, including a merino version and a beige melange colour. Measurements are on each product page. | 130 | none in sheet ("oversized sweater vest women" is PDP row 9) | 2 |
| 5 | /shop/sets | Merino Wool Hat and Scarf Sets \| Autumn & Wool | 46 | Merino wool hat and scarf sets | Merino wool hat and scarf set from Autumn & Wool. Choose a colour on the product page, which shows fibre and sizing details. | 124 | none in sheet ("merino hat and scarf set" is PDP row 12) | 1 (thin, see section 5) |
| 6 | /shop/gift | Gift Cards for Wool Knitwear \| Autumn & Wool | 45 | Gift cards for wool knitwear | Digital gift card for Autumn & Wool knitwear, from €25. Read the product page for how the card is delivered and used before you buy. | 133 | none in sheet. Row 19 ("wool gifts for her") is assigned to page 7 to avoid two pages for one query | 1 (owner decision, see section 5) |
| 7 | /shop/winter-wool-gifts | Wool Gifts for Her This Winter \| Autumn & Wool | 46 | Wool gifts for her | Wool gifts for her: a merino hat and scarf set, a rib-knit beanie and a digital gift card. Details are on each product page. | 124 | "wool gifts for her" (row 19, "gift guide page", owner decides page) | 3 |

Check on every title: all are at or under 60 characters and end with "| Autumn & Wool". Check on every meta:
all are between 120 and 155 characters.

Owner decisions and [CHECK] items in the table:
- [CHECK] Sweaters: confirm all 13 are women's sizing before the title says "for Women". "Women's" appears on one product only.
- [CHECK] Cardigans, beanies, vests, sets: confirm each product page shows fibre and garment measurements. The meta says so.
- [CHECK] Beanies: the beanie is named "Unisex" on the page, so "unisex fit" is taken from the title, not a size chart.
- [CHECK] Gift: confirm delivery and use terms. The meta says "delivered and used"; no delivery or redemption detail was visible.

## 2. Intro paragraphs (page description field, 40 to 70 words)

Intro words are counted on the paragraph itself.

**/shop/sweaters (43 words)**
Wool sweaters for women, including raglan, side-slit, stand-collar and turtleneck styles. Each product page shows the colours on offer and the fibre [CHECK]. Some pieces are oversized, so compare the garment measurements with your usual size. The size guide has the full chart.

**/shop/cardigans (46 words)**
Wool cardigans in open-front, long shawl-collar and raglan styles. The current cardigans include a 100% wool long shawl cardigan, an open-front cardigan with side slits and a merino wool raglan cardigan. Compare the garment measurements on each product page with your usual size before you order.

**/shop/beanies--hats (42 words)**
Rib-knit wool beanies. The current beanie is the Merino Rib-Knit Beanie, sold in a unisex fit [CHECK]. Colours, fibre and size details are on the product page. The hat and scarf set is on the Sets page and the Winter Wool Gifts page.

**/shop/vests (42 words)**
Oversized V-neck wool sweater vests. The current range has an oversized merino wool V-neck sweater vest and an oversized wool V-neck vest in beige melange. Garment measurements are on each product page. Compare them with your usual size before you choose one.

**/shop/sets (48 words)**
A merino wool hat and scarf set, the only set in the current range. Choose a colour on the product page, which shows the fibre and size details. The set is also listed on the Winter Wool Gifts page. Scarf and hat are sold together as one product.

**/shop/gift (42 words + [CHECK])**
Digital gift card for Autumn & Wool knitwear, starting from €25.00. The card is listed as a product, so check the product page for how it is delivered and how it can be used. Use it on any knitwear in the shop [CHECK: confirm redemption terms before publishing].

**/shop/winter-wool-gifts (43 words)**
Wool gifts for her, from the current range: a merino hat and scarf set, a unisex merino rib-knit beanie and a digital gift card for Autumn & Wool knitwear, starting from €25.00. Each product page has its own colours, fibre and size details [CHECK].

## 3. Canonical: what the owner can check in Squarespace

What I could not verify:
- The canonical tag on each category page. The fetch cannot read the `<head>`. Issue 146 reports `/shop`. I did not confirm it.
- Whether Squarespace offers a canonical or SEO control on category pages. The exact menu names are unknown to me.
- The raw meta description of `/shop/sweaters`. Issue 146 says it is empty. The JSON for `/shop/sweaters` returns
  `seoDescription` "Shop wool cardigans, sweaters, sweater vests, beanies and scarves at Autumn & Wool. Browse the
  collection and explore sizes, materials and care details." That text is store-level, and the category's own field
  could not be read. This conflict is unresolved.
- The JSON for `/shop/sweaters` and `/shop/cardigans` returned the same `seoTitle` ("Shop wool sweaters, cardigans &
  accessories | Autumn & Wool") and the same `title` ("The collection"). This suggests the category pages may be views
  of the store page and share its SEO fields. [CHECK: verify in the admin]

Steps for the owner (do these in the Squarespace admin, not from this file):
1. Open the Pages panel. Check whether /shop/sweaters, /shop/cardigans, etc. appear as their own pages, or only as
   category filters on the Shop page.
2. If a category is its own page: open its page settings (Pages panel > that page > settings > SEO). Write down
   the exact labels you see for the search title, search description and any canonical or "canonical URL" field.
   Take a screenshot. Do not change any URL slug.
3. If the categories are filters on the Shop page, or no canonical field exists on them: they cannot carry their own
   canonical or meta. Note "no control" for each page.
4. Record the result on issue 146 with the screenshots.

Fallback if no control exists: record it on issue 146, and treat `/shop` as the only rankable shop page. Keep the
category titles and intros as on-page text only if they can be applied. Do not add new category pages or change slugs
to work around this. Keyword mapping then moves to `/shop` or to product pages (see keyword sheet rows 18 and 19).

## 4. Paste checklist (owner, one line per page)

- [ ] /shop/sweaters | SEO title: Wool Sweaters for Women | Autumn & Wool | Meta: Wool sweaters for women in raglan, side-slit, stand-collar and turtleneck styles. Check fibre and garment measurements on each product page. | H1: Wool sweaters for women | Intro: section 2, sweaters paragraph
- [ ] /shop/cardigans | SEO title: Wool Cardigans, Open-Front and Long | Autumn & Wool | Meta: Wool cardigans in open-front, long shawl-collar and raglan styles. Check fibre and garment measurements on each product page. | H1: Wool cardigans: open-front and long | Intro: section 2, cardigans paragraph
- [ ] /shop/beanies--hats | SEO title: Wool Beanies | Autumn & Wool | Meta: Merino rib-knit beanie in a unisex fit, with colours and fibre details on the product page. Browse all wool knitwear from Autumn & Wool. | H1: Wool beanies | Intro: section 2, beanies paragraph
- [ ] /shop/vests | SEO title: Oversized Wool Sweater Vests | Autumn & Wool | Meta: Oversized V-neck wool sweater vests, including a merino version and a beige melange colour. Measurements are on each product page. | H1: Wool sweater vests | Intro: section 2, vests paragraph
- [ ] /shop/sets | SEO title: Merino Wool Hat and Scarf Sets | Autumn & Wool | Meta: Merino wool hat and scarf set from Autumn & Wool. Choose a colour on the product page, which shows fibre and sizing details. | H1: Merino wool hat and scarf sets | Intro: section 2, sets paragraph
- [ ] /shop/gift | SEO title: Gift Cards for Wool Knitwear | Autumn & Wool | Meta: Digital gift card for Autumn & Wool knitwear, from €25. Read the product page for how the card is delivered and used before you buy. | H1: Gift cards for wool knitwear | Intro: section 2, gift paragraph (clear [CHECK] first)
- [ ] /shop/winter-wool-gifts | SEO title: Wool Gifts for Her This Winter | Autumn & Wool | Meta: Wool gifts for her: a merino hat and scarf set, a rib-knit beanie and a digital gift card. Details are on each product page. | H1: Wool gifts for her | Intro: section 2, winter paragraph

Before pasting, for each page: (a) do the canonical check in section 3; (b) if no SEO fields exist on that page, skip the title and meta lines and record it on issue 146; (c) remove every [CHECK] marker.

## 5. Open items for the owner (not decided here)

- Thin categories: beanies (1 product), sets (1), gift (1). Merge, hide, or keep is an owner decision (aw-ecommerce-seo step 5).
- The gift page holds only the digital gift card. Row 19 of the keyword sheet proposes a gift guide page; the owner decides which of /shop/gift or /shop/winter-wool-gifts stays as the gift page.
- The shared H1 "Wool sweaters, cardigans and accessories from Riga" appears on all seven pages. The new H1s replace it only if the H1 field is editable on each page. Not verified.
- "from Riga" in the current H1 is a studio location. Origin and "handmade" wording is still open in issue 148. No new copy here uses "Riga", "handmade", "hand-knitted", "sustainable", "organic", "eco", "Italian" or any yarn-origin claim.
- Product counts differ between the rendered cards and the "No results found" lines. Re-count in the admin.
- Prices shown are from the live pages on 2026-12-05 and may change. Intros quote "€25.00" only for the digital gift card.
