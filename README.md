# cloro skills

Agent skills for the [cloro API](https://cloro.com). With them, any coding agent can get the answers that ChatGPT, Gemini, Google AI Mode, Bing AI Mode, Meta AI and Google AI Overview give, and the Google Search, Google News and Bing Search results, as structured JSON. The agent can track a brand in AI answers, track Google rankings and collect AI answers at volume.

A skill is a folder with a `SKILL.md` file and, where necessary, reference files. Any agent that reads `SKILL.md` files can use these skills: Claude Code, Codex, Cursor and others.

## Install

In Claude Code, install the cloro plugin. It adds the 17 skills and connects the cloro MCP server:

```
/plugin install cloro --marketplace cloro-dev/skills
```

This works in one step on Claude Code 2.1.275 or later. On an earlier version, run `/plugin marketplace add cloro-dev/skills`, then `/plugin install cloro@cloro`. The MCP server asks you to sign in to cloro the first time a tool runs.

For other agents (Codex, Cursor and others), add the skills only:

```bash
npx skills add cloro-dev/skills
```

To add one skill, add `--skill <name>`, for example `--skill chatgpt`. Without Node.js, clone this repo and copy the folders under `skills/` into the folder where your agent reads skills.

Then get an API key from the [dashboard](https://dashboard.cloro.com) and set it as `CLORO_API_KEY`. The free tier gives up to 3,000 free credits each month and 1 concurrent request, with access to all endpoints. No card is necessary.

For an agent that calls tools at run time, also connect the [cloro MCP server](https://github.com/cloro-dev/mcp-server) at `https://mcp.cloro.dev/mcp`. The skills tell the agent which tool to call and how to read the result.

## The skills

| Skill | What it does |
|---|---|
| [`cloro-api`](skills/cloro-api/SKILL.md) | Start here. Auth, MCP or REST or SDK, sync or async, credits and success billing, retries, rate and concurrency limits. Routes each task to the right skill |
| [`chatgpt`](skills/chatgpt/SKILL.md) | ChatGPT answers with citations, shopping cards, ads and the query fan-out |
| [`gemini`](skills/gemini/SKILL.md) | Gemini answers with grounded sources, places and shopping cards |
| [`google-ai-mode`](skills/google-ai-mode/SKILL.md) | Google AI Mode answers with sources, citation pills, places, shopping cards and ads |
| [`bing-ai-mode`](skills/bing-ai-mode/SKILL.md) | Bing AI Mode answers with sources and citation pills, by country and US state |
| [`meta-ai`](skills/meta-ai/SKILL.md) | Meta AI answers with sources and citation pills, by country and US state |
| [`google-ai-overview`](skills/google-ai-overview/SKILL.md) | The Google AI Overview and all its cited sources, by keyword and location |
| [`google-search`](skills/google-search/SKILL.md) | Google results as JSON: organic results, People Also Ask, local pack, shopping, ads. City and device targeting, up to 3 pages, or up to 10 on a phone, raw HTML |
| [`bing-search`](skills/bing-search/SKILL.md) | Bing results as JSON: organic results, ads and the Bing AI Overview with its cited sources, by country |
| [`web-search`](skills/web-search/SKILL.md) | Live web search for an agent or a RAG pipeline: one Google search, returned as a short context with the AI Overview, the top results and their links |
| [`google-news`](skills/google-news/SKILL.md) | Google News articles with source, date and thumbnail |
| [`serp-research`](skills/serp-research/SKILL.md) | Rank tracking and SERP research at scale: thousands of keywords a day, on a schedule, into a warehouse |
| [`llm-answer-monitoring`](skills/llm-answer-monitoring/SKILL.md) | Collect AI answers for a prompt set across engines, once or on a schedule, at volume. Build a dataset of AI answers |
| [`ai-visibility-tracking`](skills/ai-visibility-tracking/SKILL.md) | Measure a brand in AI answers: mention rate, citation share and the rival brands that the engines name |
| [`ai-seo-audit`](skills/ai-seo-audit/SKILL.md) | AI SEO (GEO, AEO) audit: the prompts where rivals are named and the brand is not, the pages the engines cite, the brand's page compared with them, and the actions to take |
| [`serp-analysis`](skills/serp-analysis/SKILL.md) | Analyze the Google results page for a keyword: intent, ranking page types, AI Overview sources, People Also Ask, and a content brief |
| [`deep-research`](skills/deep-research/SKILL.md) | Research a topic across many Google and Google News searches and AI answers, and write a report with a dated source for each claim |

## How cloro gets the data

cloro sends each prompt to the real product, ChatGPT or Google AI Mode for example, in a logged-out browser session in the country you select. The result is what a user in that country sees, parsed into JSON. It is not the answer of the vendor's model API. cloro charges only for results: a request that fails costs nothing.

## Data and privacy

The skills and the plugin send data to two cloro services only:

- `https://api.cloro.dev`: the REST API. The skills send your prompts, queries and request options, with your `CLORO_API_KEY`.
- `https://mcp.cloro.dev/mcp`: the MCP server. It sends the same data to the REST API for you, after you sign in to cloro.

The `deep-research` skill also tells the agent to read the result pages with its own fetch tool. Those requests go to the sites in the results, not to cloro.

cloro deletes finished async tasks about 24 hours after creation. See the [privacy policy](https://cloro.com/privacy/), the [Data Protection Agreement](https://cloro.com/dpa/) and the [terms](https://cloro.com/terms/).

## Links

- [API reference](https://cloro.com/docs/api-reference/introduction)
- [Pricing](https://cloro.com/pricing/)
- [MCP server](https://github.com/cloro-dev/mcp-server)
- [Python SDK](https://github.com/cloro-dev/cloro-python), [TypeScript SDK](https://github.com/cloro-dev/cloro-node)
- [geo-tracker](https://github.com/cloro-dev/geo-tracker): a scheduled AI visibility tracker that stores answers in your Postgres

## License

MIT. See [LICENSE](LICENSE).
