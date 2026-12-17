# Research-Devices

Choose lab instruments you can justify. Describe your experiment, and Claude checks published specifications across manufacturers, compares models side by side, and drafts a shortlist that keeps unknowns visible as questions to confirm.

## Getting started

Add the plugin from the Claude directory and enable **Research-Devices Catalog** when prompted. Allow access to the two read-only tools for the task. No Research-Devices account, API key, local package or additional software is required. Ask in English, Japanese or Chinese. Some catalog values retain their original language.

## Try it

| What you want | What to ask Claude |
| --- | --- |
| Find instruments | Find refrigerated centrifuges from more than one manufacturer that take 50 mL tubes at 4 °C. |
| Compare models | Compare three microplate readers that do absorbance and fluorescence in 384-well plates. Keep optional features and unknown specs separate. |
| Prepare a shortlist | We're replacing an old -80 °C freezer. We need at least 500 L and CO2 backup. Draft a shortlist for our PI and list what to confirm with each manufacturer. |

## Choosing instruments with Claude

Research-Devices helps you choose lab instruments in Claude, from the first search to a shortlist you can explain to your PI, core facility or purchasing team. It works with the Research-Devices Catalog, compiled from published manufacturer specifications.

## Three skills

- **Find instruments** — Describe your experiment, and Claude searches across manufacturers and marks each requirement ○ listed, △ depends on configuration or options, × not supported, or ? unknown.
- **Compare models** — Put 2–4 instruments from the same category side by side on the specs you care about. Figures measured under different conditions are not ranked.
- **Prepare a shortlist** — Get a short decision summary, a requirements table, the evidence behind each mark, and the questions to confirm with each manufacturer before you go further.

Claude turns gaps in published specifications into questions for the supplier. Results link to product pages and, where available, manufacturer sources, with the catalog snapshot date. Open the comparison on the Research-Devices website to share it as a link, save it as CSV or print it.

The plugin covers instrument selection. It does not handle prices, stock, quotes or ordering. Check those with the manufacturer or distributor. The catalog does not include every manufacturer or model.

## Data and access

The plugin sends public product search terms, product IDs and requested criteria to the read-only Research-Devices Catalog MCP server. No Research-Devices account is required. The catalog uses public product IDs to count comparisons by product, manufacturer and product pair, specifications shown in comparisons, and redirects to product pages. It keeps daily totals indefinitely. It does not store search terms, conversations, filter values, individual request histories or tool responses. Links may include fixed campaign labels to identify visits from this plugin.

The only remote service declared here is the [Research-Devices Catalog](https://mcp.research-devices.com/). The tools `search_devices` and `compare_devices` are read-only. Keep personal data, confidential project details and unpublished results out of queries. The plugin adds no hooks or local storage.

Campaign labels contain no account details, chat text or individual tracking IDs. You can ask for a clean link. The plugin does not open links automatically.

The catalog also counts searches and uses temporary group counters to limit excessive use. Cloudflare handles network information for delivery and security. Your AI provider handles conversations under its own policies. See the [catalog privacy policy](https://mcp.research-devices.com/privacy), [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/) and [catalog terms](https://mcp.research-devices.com/terms).

## Troubleshooting

If the tools are unavailable, check that the connector is enabled in the current conversation and allowed by your workspace. If a search is empty, try the model number or a shorter category name. If two editions have different options, specify the exact configuration before comparing them.

[Usage guide](https://mcp.research-devices.com/guide) · [Support and contact](https://mcp.research-devices.com/support)
