---
name: upsellplus-store-review
description: Review how a merchant's UpsellPlus offers are performing and name the top 3 actions. Use when the merchant asks for a review, a health check, or how their upsells are doing.
---

# UpsellPlus store review

Needs the UpsellPlus MCP server connected. This skill only reads data; change nothing.

1. Call `get_store_overview`.
2. Call `get_upsell_performance` with `period` "last_30_days" and `breakdown` "offer".
3. Call `get_coverage_gaps` and `get_strategy_recommendations`.
4. If the overview shows running A/B tests or holdouts, call `get_experiment_results` for each.
5. Reply with:
   - Three lines of numbers: offer revenue, revenue per impression (RPI) and attach rate.
   - The top 3 actions, ranked by money at stake (missed cart value, revenue of the offers involved). Each action gets one sentence on why, from the data, and its UpsellPlus link (`appUrl`).
