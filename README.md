# Vairogs MCP — Latvian law server

Remote [MCP](https://modelcontextprotocol.io) server for **[vairogs.lv](https://vairogs.lv)** — the Latvian law reader and consumer/labour-rights helper.

**Endpoint:** `https://vairogs.lv/mcp` (Streamable HTTP · anonymous · read-only)
**Registry:** [`lv.vairogs/vairogs`](https://registry.modelcontextprotocol.io/v0/servers?search=vairogs) in the official MCP Registry

Connect from claude.ai (Settings → Connectors), Claude Code, or any MCP client — just paste the endpoint URL. No API key, no OAuth.

## Tools

| Tool | What it does |
|---|---|
| `search_law_articles` | Full-text search across all in-force Latvian law articles (~1M articles, 61k+ acts, likumi.lv corpus, daily sync) |
| `search_laws` | Find a law by (partial) title |
| `get_law` | Law overview: category, status, article count, last sync |
| `get_law_article` | **Verbatim** current text of one article — always cite from this, never from model memory |
| `list_law_categories` | Corpus coverage by category |
| `search_jautajumi` | Human-verified labour-law Q&A with exact article citations |
| `recently_changed_laws` | Laws amended in the last N days ("kas mainījies šonedēļ") |
| `upcoming_laws` | Laws and amendments with a future effective date |
| `sudzibas_celvedis` | Matches a real consumer dispute to a free complaint-letter wizard on vairogs.lv |
| `corpus_status` | Corpus size + last sync date |

All tools carry `readOnlyHint` annotations. Descriptions are Latvian-first — the language users actually type.

## For humans

Setup guide in Latvian: [vairogs.lv/savienot](https://vairogs.lv/savienot)

## Notes

- Source of law texts: [likumi.lv](https://likumi.lv) (official publisher), mirrored daily. Vairogs is not an official publication — verify the in-force version on likumi.lv before filing.
- Not legal advice.
- Operated by SIA "Brain Club" (reg. 50203729831, Latvia) — first-party server for vairogs.lv.
- Discovery: [`llms.txt`](https://vairogs.lv/llms.txt) · [`/.well-known/vairogs.json`](https://vairogs.lv/.well-known/vairogs.json)
- Contact: info@vairogs.lv
