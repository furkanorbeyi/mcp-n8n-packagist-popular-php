# packagist-popular-php — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://packagist.org/explore/popular.json` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/packagist-popular-php
- **Apify Actor ID:** `furkan_orbeyi/packagist-popular-php`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-packagist-popular-php": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/packagist-popular-php"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "name": "symfony/deprecation-contracts",
  "description": "A generic function and convention to trigger deprecation notices",
  "url": "https://packagist.org/packages/symfony/deprecation-contracts",
  "downloads": 1037428304,
  "favers": 2104,
  "_sourceUrl": "https://packagist.org/explore/popular.json",
  "_extractedAt": "2026-12-01T12:47:12.998Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~packagist-popular-php/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
