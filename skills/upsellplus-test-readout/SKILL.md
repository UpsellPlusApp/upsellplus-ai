---
name: upsellplus-test-readout
description: Report the result of an UpsellPlus A/B test or holdout and the next step. Use when the merchant asks how a test is going or which variant won.
---

# UpsellPlus test readout

Needs the UpsellPlus MCP server connected. This skill only reads data; change nothing.

1. Call `list_experiments`. Pick the test the merchant named, otherwise the most recent one.
2. Call `get_experiment_results` with its id.
3. Report the verdict exactly as UpsellPlus gives it. If the result is not significant, do not call a winner. Include the change in revenue per shopper and the chance to beat control.
4. Next step: if there is a winner, link to the test in UpsellPlus to apply it. If not, say how long it has run and whether to keep waiting.
