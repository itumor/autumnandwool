# llms.txt draft notes, 2026-12-05 (issue #149)

Status: DRAFT for owner. Nothing live was changed. `llms.txt` (repo copy) was not edited, nothing committed.
Draft: `business-os/seo-marketplace/2026-12-05-llms-draft.txt`.

## How this was checked
- Base: current repo `llms.txt`. Its sections, facts block and URLs are kept, except the items listed below.
- Live `llms.txt`: fetched 2026-12-05. The fetch returned a summary, not the raw file. It matched the repo copy on every fact it covered and counted 22 product lines (see open question 1).
- 22 product pages fetched live on 2026-12-05: H1, price, the "Material:" line and the size line as shown. Fetched text is quoted by a summariser, not raw HTML. Each H1 and price needs a quick check on the live page before upload (open question 2).
- `/shipping-returns`, `/faq`, `/about` fetched 2026-12-05 with the same caveat.
- No shell in this session: nothing could be run, and the byte size below is an estimate.

## Change list versus the current `llms.txt`

### A. Facts block
| Line | Current | Draft | Why |
|---|---|---|---|
| Opening paragraph, process sentence | "Pieces are knitted on a manual knitting machine in Latvia, then hand-sewn, washed and pressed before shipping." | "Pieces are machine-knitted on a manually operated machine, then sewn and finished by hand." | Issue asks for the About page wording. This is the About sentence verbatim. "in Latvia" (origin claim, README s7 C-04 still open) and "washed and pressed" (not in the About sentence) removed. Owner can re-add after issue 148 decides the wording. |
| Returns | "Unworn, unwashed items in their original condition within 14 days of delivery; you pay return postage unless the item arrived damaged or incorrect. Exchange = new order, then return the original." | "Unworn, unwashed items in their original condition can be returned within 14 days of delivery. You pay return postage unless the item arrived damaged or incorrect. Exchange = new order, then return the original." | Both /shipping-returns and /faq say "can be returned within 14 days of delivery". The current line dropped "can be returned". Sentence split to match the page. |

Delivery line (Shipping) kept as it was. The pages disagree on wording (see open question 6), so the current line stays.

### B. Product lines (22 of 22)
Each line now uses the live H1 as the name, then price, then fibre, then sizes. Only facts seen on the live page are written.

| # | Current link text | New name (live H1) | Price | Fibre line added | Sizes added |
|---|---|---|---|---|---|
| 1 | Digital Gift Card for Wool Knitwear | same | from EUR 25.00 (page lists 25 to 250) | none on page | none |
| 2 | Oversized Merino Wool Sweater Vest | Oversized Merino Wool V-Neck Sweater Vest | EUR 126.00 | 100% extra-fine merino wool | none shown (measurements only) |
| 3 | Merino Wool Raglan Cardigan in Black, Brown or Blue | Merino Wool Raglan Cardigan | EUR 160.00 | 100% merino wool | one size (per fetch, verify) |
| 4 | Lambswool Raglan Crew Sweater, Brown | Lambswool Raglan Crew Sweater - Brown | EUR 136.00 | 100% lambswool (pure new wool) | S, M, L, XL |
| 5 | Distressed Oversized Wool Raglan Sweater | same | EUR 155.00 | wool (no % on page) | none |
| 6 | Women's Classic Lambswool Crew Sweater | Women’s Classic Lambswool Crew Sweater | EUR 136.00 | 100% lambswool (pure new wool) | S, M, L, XL |
| 7 | Lambswool Raglan Crew Sweater, Green | Lambswool Raglan Crew Sweater - Green | EUR 136.00 | 100% lambswool (pure new wool) | S, M, L, XL |
| 8 | Merino Raglan Sweater, Dusty Pink | Merino Wool Raglan Sweater - Dusty Pink | EUR 155.00 | merino wool (no % on page) | S/M, L/XL |
| 9 | Merino Striped Oversized Sweater | same | EUR 165.00 | 100% merino wool | none |
| 10 | Long Wool Shawl Cardigan, 100% Wool | 100% Wool Long Shawl Cardigan | EUR 145.00 | 100% pure new wool | S, M, L, XL |
| 11 | Open-Front Wool Cardigan with Side Slits | same | EUR 155.00 | 100% pure new wool | none |
| 12 | Pure Wool Stand-Collar Sweater, Blue | Pure Wool Stand-Collar Sweater - Blue | EUR 136.00 | 100% pure new wool | S, M, L, XL |
| 13 | Pure Wool Side-Slit Sweater, Light Grey | Pure Wool Side-Slit Sweater - Light Grey | EUR 136.00 | 100% pure new wool | S, M, L, XL |
| 14 | Pure Wool Stand-Collar Sweater, Beige | Pure Wool Stand-Collar Sweater - Beige | EUR 136.00 | 100% pure new wool | S, M, L, XL |
| 15 | Pure Wool Side-Slit Sweater, Camel | Pure Wool Side-Slit Sweater - Camel | EUR 136.00 | 100% pure new wool | S, M, L, XL |
| 16 | Merino Rib-Knit Beanie, Unisex | Merino Rib-Knit Beanie - Unisex | EUR 45.00 | 100% extra-fine merino wool ("Italian-spun yarn" removed) | one size (per fetch, verify) |
| 17 | Merino Wool Hat & Scarf Set in Black, Gray or Brown | Merino Wool Hat & Scarf Set | EUR 110.00 | 100% extra-fine merino wool ("Italian-spun yarn" removed) | beanie one size, fits 54-58 cm heads; scarf approx. 190 x 36 cm |
| 18 | Oversized Merino Turtleneck, Dusty Pink | Oversized Merino Turtleneck — Dusty Pink Raglan | EUR 155.00 | merino wool (no % on page) | none shown |
| 19 | Lightweight Merino Turtleneck, 12 Colours | same | EUR 110.00 | 100% merino wool | XS, S, M |
| 20 | Long Wool Shawl Collar Cardigan | Long Wool Cardigan with Shawl Collar | EUR 145.00 | 100% pure new wool | S, M, L, XL |
| 21 | Oversized Wool Raglan Sweater, Beige Melange | Oversized Wool Raglan Sweater — Beige Melange | EUR 155.00 | 100% pure wool (copied as on page) | none |
| 22 | Oversized Wool V-Neck Vest, Beige Melange | Oversized Wool V-Neck Vest - Beige Melange | EUR 126.00 | wool (no % on page) | none shown |

Totals: 22 prices added (gift card as "from"). 21 fibre lines added (gift card has none). 14 products have a size line ("one size" counts; items 3 and 16 are from the fetch summary). 5 names unchanged (items 1, 5, 9, 11, 19); 17 names changed, all to the live H1.

Colour words removed from link text, because the live H1 does not have them: "in Black, Brown or Blue" (3), "in Black, Gray or Brown" (17), ", Unisex" moved into the H1 form (16). Colour words the H1 does not carry are not added (see open question 4).

Punctuation: dashes and "x" written in ASCII (" - ", "54-58", "190 x 36"), as in the current file. The H1 dashes in items 18 and 21 and the apostrophe in item 6 are as shown in the fetch (em dash, curly apostrophe). Check against the live page.

### C. Claims removed or neutralised
- "Italian-spun yarn": yarn-origin claim, removed from the fibre line of items 16 and 17 (fibre kept as "100% extra-fine merino wool").
- "in Latvia" and "washed and pressed": removed from the process sentence (see A). Origin claim still open.
- Link text and descriptions in the current file: no "hand-knitted", "handmade", "sustainable", "organic", "eco", "Italian" or yarn-origin claim outside URLs. The only occurrences were in URL slugs (below), so there was nothing else to remove.
- URL slugs: unchanged, as instructed. Count in the current file: "hand-knitted" 12 (items 4 to 15), "sustainable" 4 (items 3, 4, 19, 21), "handmade" 1 (item 3), "organic" 3 (items 13, 15, 20). These slugs stay in the Products block.

### D. Kept on purpose (not changed)
- Materials line ("merino wool, lambswool or pure new wool. The exact fibre is on each product page."). The issue calls it generic, but the brief says keep the facts block and change only the listed items. Open question 3 proposes wording for the owner to choose.
- All URLs (Products, Pages, Policies, Guides), Key facts other than Shipping/Returns, Care, Sizes, Prices, Contact line.
- Pages and guide list: unchanged.

## Owner upload steps (from the earlier repo notes)
Taken from `evidence/seo-audit-2026-11-10/live-changes/batch5-speed-cookie-llms.md` (section D) and `evidence/seo-audit-2026-11-10/backup/admin-recon.md` (item 15). The steps are the ones the earlier run used. Nothing else was added.
1. Get the owner go-ahead. SEO-46 and SEO-60 both list "owner go-ahead" or "file upload" as the layer. SEO-60 also depends on SEO-51 (one URL per search); SEO-51 status is not in the repo.
2. Open the Squarespace admin, SEO > LLMS.txt tab (`/config/seo`, "SEO SETTINGS" > LLMS.txt; batch5 log calls it Marketing > SEO > LLMS.txt).
3. Select all in the editor and paste the full draft text (the earlier run used keyboard paste into the textarea).
4. Check the editor length against the file length. The earlier run compared the two counts and they matched. Em dashes and the curly apostrophe count as one character each, so check the count on the editor, not the byte count.
5. Save. The earlier run closed the panel once Save was greyed out.
6. Public check after about 60 seconds: open https://www.autumnandwool.com/llms.txt. Expect 22 product lines, the new process sentence and the new returns sentence. Check that "as checked" does not appear (SEO-60 check).
7. Do not touch the URL Mapping `/llms.txt -> static1...` or the Not Linked page "llms.txt". The earlier run left both alone; the editor content is what the public URL serves.
8. After upload, update the repo `llms.txt` to match the live file in a separate step (the repo file mirrors the live one). Not done here.

## Open questions for the owner
1. The issue says 23 product links. The repo file and the live fetch both have 22 (items 1 to 22 under Products). Which line is the 23rd, or is the count from another copy?
2. Verify the H1s and prices on the live site before upload. The fetch returned them as quoted text. Items to look at closely: the dashes in items 18 and 21, the apostrophe in item 6, and the "one size" wording for items 3 and 16.
3. Materials line: keep, or replace? Option: "Materials: merino wool, lambswool or pure new wool, as stated for each product below." Owner decides.
4. Colour names: removed from the H1-based names for items 3 and 17. Colours are not on the H1 for items 2, 3, 5, 6, 9, 10, 11, 16, 17, 19 and 20. Do you want colours back in the link text (from the page's own colour list), or are the H1s enough?
5. Fibre: four products have no fibre %: items 5 ("wool"), 8 ("merino wool"), 18 ("merino wool"), 22 ("wool"). Item 21 says "100% pure wool" (not "pure new wool"), copied as on the page. Owner to confirm the % and wording.
6. Delivery and returns wording differs between /shipping-returns and /faq: "shown at checkout" vs "offered at checkout" (free shipping); "You cover" vs "You pay" (return postage, the draft keeps "You pay" from the FAQ); "in 2-5" vs "within 2-5 working days" (dispatch); "5-10 days" vs "about 5-10 working days" (Europe); exchange wording ("once the return arrives" vs "within 14 days"). The current file's lines were kept where the pages differ. Owner picks one wording for both pages and for llms.txt.
7. Contact: the line says "Replies within 1-2 business days". The handbook and CRO notes quote 24 hours on the contact page. Not checked this run. Owner to confirm.
8. Extra-fine and "Italian-spun": "extra-fine" is kept because it is the page's fibre wording. aw-product-page-copy lists it as a claim needing evidence. Owner to confirm or drop. "Italian-spun" is removed as a yarn-origin claim.
9. Process sentence: the draft uses About wording and drops "in Latvia" and "washed and pressed". Issue 148 decides the final wording; the draft can change once it does.
10. "One size" for items 3 and 16 comes from the fetch summary. Confirm on the page.
11. Price format: the draft writes "EUR 136.00" as shown on the page. The current file writes no price, so there is no earlier convention. Owner to say if "EUR 136" is preferred.
12. Price changes after today: the SEO review must re-check all 22 prices monthly, as the 21 Oct diff note says.

## Size
Estimated about 7.7 KB (under the 10 KB limit). No shell was available, so the exact byte count was not measured.

## Sources
- Repo: `llms.txt` (base), `business-os/seo-marketplace/2026-10-21-llms-txt-diff.md`, `business-os/seo-marketplace/2026-11-10-seo-reaudit.md` (SEO-46, SEO-60, finding 11, change log), `business-os/seo-marketplace/geo-2026-11-25/07-product-facts.md`, `business-os/seo-marketplace/geo-2026-11-25/00-OWNER-ACTIONS.md`, `business-os/seo-marketplace/2026-11-25-geo-roadmap.md`, `business-os/seo-marketplace/geo-2026-11-25/CONTEXT.md`, `evidence/seo-audit-2026-11-10/live-changes/batch5-speed-cookie-llms.md`, `evidence/seo-audit-2026-11-10/backup/admin-recon.md`, `PROJECT-HANDBOOK.md`.
- Live (fetched 2026-12-05): https://www.autumnandwool.com/llms.txt, the 22 product pages listed in the draft, https://www.autumnandwool.com/shipping-returns, https://www.autumnandwool.com/faq, https://www.autumnandwool.com/about.
