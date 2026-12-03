# Roadway for Cursor

Ask your Roadway AI Coworkers about campaign performance, full-funnel metrics, CAC and payback from inside Cursor.

Roadway is the AI platform performance marketers use to build autonomous advertising systems. This plugin connects Cursor's agent to the Roadway MCP server so you can talk to the Coworkers in your workspace, each grounded in your goals, funnel, guardrails and memory.

## What you can do
- Ask a Coworker about spend, conversions, CAC, payback, channels, campaigns, pages and trends
- Follow up in the same conversation (each answer links to the thread in Roadway)
- Pull a metric over time as structured rows to chart or tabulate, grouped and filtered by channel, traffic source or campaign
- Ask Roadway to create pages, AI Coworkers or workflows in your workspace

The plugin never changes an ad account or any other connected app on its own. A requested change comes back with a link to it in Roadway, and nothing changes until you approve it there.

## Setup
1. Install the plugin from the Cursor Marketplace.
2. When prompted, sign in to Roadway (OAuth). You see only what your Roadway user can see.
3. Ask the agent, for example: "Ask my Google Ads Coworker why CAC rose last week."

Server: `https://production.api.roadwayai.com/mcp` (Streamable HTTP, OAuth 2.1 with PKCE).

Requires a Roadway account: https://www.roadwayai.com/starter

## Tools
| Tool | What it does |
| --- | --- |
| `ask_roadway` | Starts or continues a conversation with one of your workspace's AI Coworkers and returns the answer and a thread link |
| `list_metrics` | Lists the metrics your workspace defines, with the granularities and dimensions each can be read at (read-only) |
| `list_dimension_values` | Lists the most common traffic source, channel and campaign values, to use as filters (read-only) |
| `get_metric_data` | Returns one metric over time as rows, by day, week, month, quarter or year, grouped and filtered by its dimensions (read-only) |

## Example prompts
- Compare spend, conversions and payback across all my channels for the last 30 days.
- Which Meta ad sets are above our CAC guardrail right now?
- Summarize this month's performance against our goal and flag the biggest risks.
- Set up a weekly workflow that reports channel performance to Slack every Monday.

## Privacy and support
- Privacy policy: https://www.roadwayai.com/privacy-policy
- Terms: https://www.roadwayai.com/terms-of-service
- Support: contact@roadwayai.com

## License
MIT
