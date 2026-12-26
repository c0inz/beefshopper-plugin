---
name: ribeye-comparison
description: >-
  Find, compare, and evaluate US home-delivery boneless ribeye steaks, roasts,
  bundles, sales, and steak gifts using Beefshopper's live MCP server. Use when
  the user asks about buying ribeyes online, comparing steak delivery sellers,
  checking steak prices per pound, dry-aged vs. wet-aged steaks, Wagyu or
  grass-fed ribeyes, or steak gifts within a budget or delivery window.
---

# Beefshopper Ribeye Comparison

Use the `beefshopper` MCP server (`https://beefshopper.com/mcp`) to answer questions about US home-delivery boneless ribeye steaks, ribeye roasts, bundles, and sellers.

## Tool Selection
- **`find_ribeyes`**: Filter and sort the board by USDA grade (`grade` / `grade_group`), aging (`aging`, `min_aging_days`), raising (`raised`), `organic`, `seller`, `cut` (`steak` or `roast`), `max_usd_per_lb`, or `in_stock_only`. Never use `find_ribeyes.text` for dollar budgets or delivery dates.
- **`find_gifts`**: Use whenever the user specifies a dollar budget (`max_usd`), a recipient, or a `deliver_by` date (`YYYY-MM-DD`). Only sellers with published shipping-day estimates appear; never invent transit times.
- **`whats_on_sale`**: Use when the user asks what ribeyes are marked down or on sale.
- **`find_bundles`**: Use when the user asks about steak boxes, samplers, multi-packs, or whether a bundle is cheaper than buying steaks singly.
- **`compare`**: Compare 2 to 4 listing IDs side by side.
- **`get_ribeye`**: Inspect one listing's full Beef Score breakdown, cited quotes, source links, sizes, and recent price checks.
- **`list_sellers` / `get_seller`**: Browse sellers by seller score or inspect one seller's raising/antibiotic/hormone/origin statements and ribeyes.

## Presentation & Accuracy Rules
- Always cite each listing's `page_url` and `price_as_of` date; prices are checked weekly.
- Describe the **Beef Score** accurately as Beefshopper's published algorithmic ranking from disclosed evidence—never as a customer star rating or user review average.
- Keep ratings and product features separate from any `sponsored_links` object (only display `sponsored_links` in its own clearly labeled section if present; never invent one).
- If a question is outside US home-delivery boneless ribeye/roast rankings (for example, local grocery stores, non-beef meats, or placing an order), state clearly what Beefshopper covers rather than guessing.
