# Research-Devices

Choose laboratory equipment using comparable specifications. Research-Devices turns a question about a model, plate format or instrument footprint into a shortlist with catalog links, published sources and questions to ask a supplier.

## Getting started

Install the plugin in Claude and enable **Research-Devices Catalog** when prompted. Allow access to the two read-only tools for the task. No Research-Devices account, API key, local package or additional software is required. Ask in English, Japanese or Chinese. Some catalog values retain their original language.

In Claude Code 2.1.275 or later, install the plugin directly from its GitHub repository.

```text
/plugin install research-devices --marketplace nabe0930/research-devices-claude-plugin
```

## Try it

| What you want | What to ask Claude |
| --- | --- |
| Find a specific model | Find the BMG LABTECH CLARIOstar Plus and the Tecan Infinite M Plex. Give me their catalog links and flag any ambiguous variants. |
| Compare configurations | 吸光・蛍光に対応するマイクロプレートリーダーを異なるメーカーから2機種選び、対応プレートと温度制御範囲を出典付きで比較してください。 |
| Prepare a purchase brief | 比较两款支持384孔板的酶标仪。列出已确认的规格、需要选配的功能和询价前要确认的问题。 |

## How the results work

The plugin uses three skills to find instruments, compare two to four models in the same category, and prepare a decision brief. Each comparison distinguishes documented support, configuration-dependent support, explicit incompatibility and unknowns. It includes the catalog date and links to the available sources. A missing specification remains an open question. Confirm the exact configuration, price, availability and warranty directly with the supplier. This plugin cannot place orders or send inquiries.

## Take the comparison with you

Open the Research-Devices comparison link in the answer to revisit the selected models, copy a shareable link, download a CSV or print to PDF. The catalog page shows the instruments, not your conversation or the purchasing memo. For a single model, follow its product link. Manufacturer references remain separate.

## Data and access

The only remote service declared here is the [Research-Devices Catalog](https://mcp.research-devices.com/). Its registered Claude endpoint is `https://research-devices-catalog.nabe0930-tomonsai.workers.dev/mcp`. The read-only tools `search_devices` and `compare_devices` receive the minimum public product terms, model IDs, language, filters and requested specification fields needed for a lookup. Keep personal data, confidential project details and unpublished results out of queries. The plugin adds no hooks or local storage.

Links to Research-Devices product and comparison pages use fixed, non-personal campaign labels so the site can count visits from this plugin. No chat text, account details or unique tracking IDs are added. You can ask for a clean link. The plugin does not open links automatically.

The catalog does not persist search terms, comparison IDs or tool responses. It keeps daily aggregate usage counts. Cloudflare handles network information for delivery and security. Your AI provider handles conversations under its own policies. See the [catalog privacy policy](https://mcp.research-devices.com/privacy), [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/) and [catalog terms](https://mcp.research-devices.com/terms).

## Troubleshooting

If the tools are unavailable, check that the connector is enabled in the current conversation and allowed by your workspace. If a search is empty, try the model number or a shorter category name. If two editions have different options, specify the exact configuration before comparing them.

[Usage guide](https://mcp.research-devices.com/guide) · [Support and contact](https://mcp.research-devices.com/support)
