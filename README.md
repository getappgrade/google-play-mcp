# Google Play MCP

This repository contains docs and skills for the AppGrade MCP server that lets AI agents explore the Google Play Store.

## Remote MCP server

- **Endpoint:** `https://mcp.getappgrade.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** API key sent in the `X-API-Key` header

To get a free API key, enter your email at [getappgrade.com/mcp/google-play](https://getappgrade.com/mcp/google-play).

### Connection

#### Claude

Run this command in your terminal:

```sh
claude mcp add \
  --transport http appgrade https://mcp.getappgrade.com/mcp \
  --header "X-API-Key: YOUR_API_KEY"
```

#### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.appgrade]
url = "https://mcp.getappgrade.com/mcp"

[mcp_servers.appgrade.http_headers]
X-API-Key = "YOUR_API_KEY"
```

#### OpenCode

Run this command in your terminal (`--global` makes the server available in every project):

```sh
opencode mcp add appgrade --global \
  --url https://mcp.getappgrade.com/mcp \
  --header 'X-API-Key=YOUR_API_KEY'
```

#### Other clients

Basic JSON configuration:

```json
{
  "mcpServers": {
    "appgrade": {
      "type": "http",
      "url": "https://mcp.getappgrade.com/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### Tools

The MCP server provides a toolset to retrieve different types of data directly from Google Play. Most of the tools support `language` and `country` parameters, and most tools support a `fields` parameter, so an agent can fetch only the fields it needs.

| Tool | Description |
| --- | --- |
| `get_app_details` | Get full details of a single app by package ID. |
| `get_app_details_batch` | Get full details for a list of apps by their package IDs in a single request. |
| `get_developer_apps` | Get all apps published by a given developer. |
| `get_chart_apps` | Get Top N apps from a Google Play chart (top grossing, top selling free, top selling paid). |
| `get_app_reviews` | Get a page of reviews for an app. Supports filters, sorting and cursor pagination. |
| `get_review_history` | Get the history of changes for a single review - how the rating or text was edited over time. |
| `find_apps` | Search Google Play apps by query, returning the top N results. |
| `get_search_suggestions` | Get Google Play search completions for a query. |
| `get_search_suggestions_batch` | Get search suggestions for a list of queries in a single request. |
| `get_similar_apps` | Get apps similar to a given app. |

## Skills

| Skill | Description |
| --- | --- |
| [`advanced-reviews-analysis`](skills/advanced-reviews-analysis/SKILL.md) | Fetch Google Play reviews, analyse them and provide a report. |
