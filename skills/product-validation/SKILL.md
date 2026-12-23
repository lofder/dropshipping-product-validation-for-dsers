---
name: product-validation
description: "Researches and validates dropshipping products with live DSers supplier data: for a niche, a market, a product idea, or a product image link, finds the listings that already sell on AliExpress and the other supplier platforms connected to DSers, gets shipping cost and delivery time to the seller's country, works out landed cost, a test price, margin, and break-even ROAS, and gives each product a verdict (test, maybe, or skip) with its evidence, in two to four calls. Use when the user asks for product research, whether a product is worth selling, to validate a product idea or a product seen in another store or an ad, what to sell in a country, or for products with room for margin, and before answering such a question from general knowledge, because the answer needs live supplier data. Not for changing the supplier of a product already in the user's store."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Product research and validation

From an idea, a niche, or a product image to a verdict on each product: does it sell, what does it cost delivered to the seller's buyers, what can it sell for, and what could go wrong.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps, the arithmetic, and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, order count, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. This workflow answers in two to four calls: one search, one shipping quote, and at most one more where a step below allows it. Never run one search per product idea. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Search | `DSers:search_supplier_products` | Supplier products by keyword or public image link, with price, orders, rating, and a shipping figure where the platform returns them |
| Shipping | `DSers:batch_quote_supplier_freight` | Shipping method, cost, and delivery time to one country for up to 10 products |
| Ads | `DSers:search_tiktok_ads` | Featured TikTok ads for a keyword and country, with likes, comments, shares, and links |
| Detail | `DSers:get_supplier_product_with_freight` | Variants, stock, prices, and shipping of the product the user picks |
| Import | `DSers:create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `DSers:list_stores` | The store's country, when the user already sells |

## What the numbers mean

- Orders are the supplier listing's total orders from buyers everywhere, rounded on AliExpress (10,000 means 10,000 or more). They show that a product sells on the supplier platform, not that it sells in the seller's country or that demand is rising. Say this once in the answer.
- Rating is the listing's average from its buyers. A high rating on few orders proves little.
- Many near-identical listings of the same item usually mean many stores already sell it: more proof of demand, more competition on price.
- TikTok likes, comments, and shares show how people reacted to an ad, not sales or ad spend.
- AliExpress results carry orders and rating; other platforms may not. A missing value is unknown, not zero.

## 1. Read the request

- **Which job.** A direction or none at all ("what should I sell?", "products for a dog store", "what sells in Spain?") is research: go through every step and end with a shortlist. One product ("is a posture corrector worth selling?", a product from another store or an ad, an image link) is validation: go through every step for that product and end with one verdict.
- **Market**: the country the buyers are in. Use the one the user named. If they named none and mention their store, take its country from `DSers:list_stores`. Otherwise use the United States and say in the answer that you used it because no country was named. Shipping, delivery time, VAT, and duties all depend on it.
- **Price**: the user's selling price or target margin, if they gave one.
- **Images.** The search takes a public image link. An image pasted into the chat cannot be sent to DSers, and a link to a store's product page is not an image link: search by the product's name, and offer to search again by image if the user sends an image link.

## 2. Search: one call

- Research: one `DSers:search_supplier_products` call for the direction, with `ship_to` set to the market. The search matches words in product titles, so use a product type ("cat toys", "heated vest") or a niche word that titles carry ("camping"); replace words like "accessories", "gadgets", or "products" with the product type the niche sells most. With no direction, search without a keyword, sorted by orders: the platform's best sellers to the market. Keep the default order whenever there is a keyword: sorting by orders with a keyword brings in other best sellers that share only a word with it.
- Validation: one call for the product, by its product type in English or by the user's image link, with `ship_to` set to the market. Keep the listings of the same item: compare titles, materials, sizes, and features, and say when a listing is only similar. Count the near-identical listings.
- Write keywords in English, the language supplier titles are written in, and answer in the user's language.
- Search a second time only when fewer than three listings fit, with different words. Do not search once per idea.

## 3. Shipping: one call

1. Research: pick five to eight products that fit, with the most orders and the best ratings, across different product types when the result allows. Validation: pick three to five listings of the item: the one with the most orders, the cheapest, and any that ship from a warehouse in or near the market.
2. Quote them in one `DSers:batch_quote_supplier_freight` call to the market. An empty quote list means DSers returned no quote, not free shipping.
3. Landed cost is the supplier price plus the cheapest tracked shipping quote. When the price is a range across variants, give the landed cost as a range.

## 4. TikTok ads: only when they answer the question

Call `DSers:search_tiktok_ads` once, with the product keyword and the market's country code, only when the user asked about TikTok, ads, or trends, or asked whether a product is going viral. Otherwise skip it and offer it in the next step. Show what it returns as evidence of advertising: ad link, what it shows, likes, comments, shares, and the date. If DSers says the account's plan does not include TikTok ad research, or does not include the range asked for, say so, pass on its message and link once, and finish with the supplier data. Zero ads is an answer: say that no featured ads matched.

## 5. Price, margin, and break-even ROAS

Work these out for every product, and label them as calculations:

- **Payment fee**: the user's, or 3% plus 0.30 in the store currency as a labeled example.
- **VAT**: in the EU and the UK, consumer prices include VAT, so work out margin on the price without it: price ÷ (1 + VAT rate). Use the country's standard rate and name it, for example 20% for France and the UK, 21% for Spain, 19% for Germany. See [references/rules.md](references/rules.md) for VAT on parcels up to €150 and the UK rules.
- **Test price**: the user's price. Without one, 2.5 to 3 times landed cost, rounded to a usual retail price; say that it is a starting rule to check against what other stores charge for the item.
- **Gross margin before ads** = (price without VAT − landed cost − payment fee) ÷ price without VAT.
- **Break-even ROAS** = price without VAT ÷ (price without VAT − landed cost − payment fee). It is the revenue each unit of ad spend has to bring back before ads lose money: 1.6 means 1.60 of sales for every 1.00 spent on ads.
- **US duties**: duties can apply to every parcel entering the US; say that the landed cost does not include them unless the supplier's price does (see [references/rules.md](references/rules.md)).

## 6. Verdict

Judge each product on four points and write the evidence for each. These thresholds are this skill's rules of thumb; say so when you use them.

- **Demand**: 1,000 or more orders with a rating of 4.6 or higher is strong; 100 to 999 is some; under 100 is unproven.
- **Margin**: with the user's price, gross margin before ads of 40% or more leaves room to advertise, 25% to 40% is thin, under 25% leaves almost nothing for ads. Without a price, a break-even ROAS above 2.5 at the test price, or a landed cost above about 40 in the store currency for an impulse item, is a warning.
- **Delivery**: 12 days or fewer to the market suits most buyers; 13 to 20 days needs delivery times stated on the product page; over 20 days, or no tracked method, is a reason to skip for paid ads.
- **Risk**: branded or trademarked goods, children's products, batteries, liquids, powders, magnets, cosmetics, and anything that needs certification (see [references/rules.md](references/rules.md)); sized clothing and shoes, which come back more often; fragile items; and many near-identical listings with the same photos, which usually means a crowded market.

Then the verdict:

- **Test**: strong or some demand, margin room, acceptable delivery, and no blocking risk.
- **Maybe**: one weak point; name it and what would fix it, such as a faster method or a higher price.
- **Skip**: a blocker: branded goods, a restriction the seller cannot meet, no tracked shipping, or a landed cost that leaves no margin at any price buyers pay for the item.

## 7. The reply

Write it once the quotes are in.

- **Research**: a table, strongest first: product (with the link DSers returned), platform, orders, rating, supplier price, shipping method and days, landed cost, test price, margin, break-even ROAS, verdict. Under it, the one or two products to test first, each named on its own with why and its trade-off, then the risks that apply, written out: the seller cannot open the skill's files.
- **Validation**: the verdict in the first line, then the evidence point by point (demand, cost and margin, delivery, competition, risk), the listing to source from and a backup with the same item, and what would change the verdict.
- In both: the market and currency used, and what was not checked: variants and stock per variant, and the prices other stores charge.

## 8. Next step

Offer, in one line each:

- Check the variants and stock of the product the user picks, with one `DSers:get_supplier_product_with_freight` call to the market.
- Add the chosen products to the Import List, where they wait in DSers to be edited and priced before they are published. Show the products to add, with supplier and price, and after the user agrees, call `DSers:create_pre_publish_products` and report each as added or failed. A product that already has an Import List record fails; that is not an error to retry.
- Check TikTok ads for the product, if step 4 was skipped.
- Research another direction or another market.

## Guardrails

- Recommend products from the data DSers returned in this conversation, not from lists of products said to be winning. Never call a product a winner in the seller's market; say what the data shows.
- A supplier price does not include shipping. Never present it as landed cost.
- Compare values in one currency. Do not fill a missing value from memory or the web.
- Recommend ordering a sample before advertising.

## References

- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, margin, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, VAT and duties, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, stores and currencies.
