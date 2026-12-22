---
name: upsellplus-offer-setup
description: Set up a new UpsellPlus offer as a draft for the merchant to review. Use when the merchant asks to create an offer or to fill a gap where shoppers see no offer.
---

# UpsellPlus offer setup

Needs the UpsellPlus MCP server connected.

1. Call `get_store_overview`. If this connection cannot make changes, say so and give the UpsellPlus link instead.
2. Pick the opportunity: the one the merchant named, or the top result of `get_coverage_gaps` or `get_strategy_recommendations`.
3. Find the products with `search_offers`, or ask the merchant.
4. Propose the offer in one short message: placement, product, discount and why. Wait for the merchant's yes.
5. Call `create_draft_offer` (or `create_draft_subscription_upgrade` for a post-purchase subscription upgrade). The draft is created turned off. Share its link and tell the merchant to review it and turn it on in UpsellPlus.
6. For bundles, free gifts, post-purchase funnels, or a recommendation with `canDraft` false, do not draft: send its UpsellPlus link (`appUrl`) instead.
