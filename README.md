# GGAID MCP Server — Live Roblox & Steam Game Analytics

Connect Claude Desktop, Cursor, Claude Code, VS Code, or Roblox Studio Assistant directly to live **Roblox** and **Steam** player telemetry, surging game rankings, spike attribution briefings, verified Roblox promo codes, head-to-head game comparisons, and SteamID / VAC ban lookups — **free, read-only, and zero API key required**.

- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://www.ggaid.com/api/mcp`
- **Documentation:** https://www.ggaid.com/developers/mcp
- **Live Platform:** https://www.ggaid.com
- **LLM Guide:** https://www.ggaid.com/llms.txt

## Quick Start

Add GGAID to your MCP client configuration (Claude Desktop, Cursor, Claude Code, or any Streamable HTTP MCP client):

```json
{
  "mcpServers": {
    "ggaid": {
      "url": "https://www.ggaid.com/api/mcp"
    }
  }
}
```

## Available Tools (9)

| Tool | Description |
| --- | --- |
| `search_games` | Search live-tracked Roblox or Steam games by title with compact CCU and creator info. |
| `get_game_details` | Get live player count, 24h peak, all-time peak, rating/Metacritic, pricing, and metadata. |
| `get_trending_games` | Fetch `most-played`, `surging`, `hidden-gems`, `on-sale`, or `steam-deck` rankings. |
| `compare_games` | Compare 2–4 Roblox or Steam games head-to-head on live CCU, peaks, and metadata. |
| `get_roblox_codes` | Retrieve verified active & expired promo codes for a Roblox game. |
| `lookup_steam_id` | Convert SteamID64 / SteamID / SteamID3 / FiveM Hex and check VAC/Game bans. |
| `get_platform_status` | Check live platform health pulse and aggregate player count for Roblox or Steam. |
| `get_spike_attribution` | Get evidence-backed spike attribution briefings for surging games. |
| `get_cross_platform_radar` | Compare live Roblox vs Steam player counts and genre momentum side by side. |

## Example Prompts

- *"Compare live player counts and 24h peaks for Blox Fruits and Steal An Egg using GGAID."*
- *"Which Roblox games are surging the most right now, and why?"*
- *"Get verified active promo codes for Fish It! on Roblox."*
- *"Convert SteamID `76561197960287930` to SteamID3 and FiveM Hex and check VAC ban status."*

## License

MIT © 2026 [GGAID](https://www.ggaid.com). Data returned by the hosted endpoint is provided for informational and analytics use with attribution to https://www.ggaid.com.
