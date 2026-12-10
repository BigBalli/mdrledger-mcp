# MDR Ledger for Claude and other MCP clients

![MDR Ledger](assets/icon.svg)

Ask an AI assistant how many adverse event reports FDA received for a medical device, which problems they describe and which reports arrived most recently, and get answers from FDA's public MAUDE data with a link to FDA's page for every record.

This repository holds:

- the connection details for the **MDR Ledger remote MCP server** at `https://mdrledger.com/mcp`,
- a **Claude plugin** that adds that server plus an `mdrledger-research` skill, which teaches Claude how to read the counts.

The server is run by [MDR Ledger](https://mdrledger.com), which loads FDA's MAUDE bulk files, including the monthly change files, with FDA's classification, 510(k) and PMA data. How the counts work: [mdrledger.com/methods](https://mdrledger.com/methods).

## What you can ask

- "What is the FDA product code for infusion pumps?"
- "How many MAUDE reports did FDA receive for product code DQY in 2025, by event type?"
- "Show me the most recent death reports for DQY, with links to FDA."
- "Compare report counts for FRN in the last 12 months with the 12 months before, by manufacturer."
- "Which FDA device problem codes describe battery problems?"

## Tools

All tools are read-only (`readOnlyHint: true`). Each answer holds at most 10 rows per table.

| Tool | What it answers |
|---|---|
| `search_product_codes` | FDA product codes for a device by name words or the start of a code, with a link to each code's reference page. |
| `find_problem_codes` | FDA device or patient problem codes by term or code number, to filter the counts. |
| `count_reports` | Report records and summary-weighted events for product codes over a receipt period, by event type, month or quarter, problem code, manufacturer and device match, optionally against the window before. |
| `list_records` | The 10 most recently received records for a query, each with dates, event type, manufacturer, brand, problem codes and a link to FDA's page. |
| `get_triage_groups` | Provisional reading groups for a query the user already sorted with the triage aid on the website. |
| `list_packages` | The evidence packages in the user's account. |

Every count answer carries FDA's statement of the data's limitations: counts describe reports received, not incidents or rates. Report narratives are never returned.

## Install

**Claude (web, desktop, mobile):** Settings, Connectors, Add custom connector, URL `https://mdrledger.com/mcp`, then sign in with your MDR Ledger account.

**Claude Code, as a plugin:**

```
/plugin marketplace add BigBalli/mdrledger-mcp
/plugin install mdrledger@mdrledger
```

**Claude Code, server only:** `claude mcp add --transport http mdrledger https://mdrledger.com/mcp`, then `/mcp` to sign in.

A free MDR Ledger account queries one product code over up to 24 months; a plan's limits carry over. Details: [mdrledger.com/connect](https://mdrledger.com/connect).

## Privacy and terms

[Privacy](https://mdrledger.com/privacy) · [Terms](https://mdrledger.com/terms) · Support: hello@mdrledger.com

## License

MIT for the files in this repository. The data is FDA's public data, served by MDR Ledger under its terms.
