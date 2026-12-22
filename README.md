# UpsellPlus for AI assistants

Skills that teach an AI assistant to use the [UpsellPlus](https://upsellplus.com) MCP server well.

## Connect

In UpsellPlus, open Home and click **Onboard your agent**, or add this remote MCP server to your assistant:

```
https://api.upsellplus.com/mcp
```

Sign-in opens in your browser.

## Install the skills

```
npx skills add UpsellPlusApp/upsellplus-ai
```

| Skill | What it does |
|---|---|
| `upsellplus-store-review` | Reviews offer performance and names the top 3 actions |
| `upsellplus-offer-setup` | Proposes an offer and creates it as a draft once you agree |
| `upsellplus-test-readout` | Reports an A/B test result and the next step |
