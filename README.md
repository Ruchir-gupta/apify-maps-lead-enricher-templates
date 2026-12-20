# Google Maps & Website Email Lead Enricher — n8n, Clay & MCP Integration Kit

Ready-to-use automation templates for **[Google Maps & Website Email Lead Enricher](https://apify.com/pulsefetch/maps-domain-outreach-enricher)** on Apify (`from $2.50 / 1,000 enriched domains`, runs with `Limited permissions`).

Turn raw Google Maps exports or business domain lists into verified outreach-ready leads with:
- **Verified business emails** + async DNS hygiene (`MX`, `SPF`, `DMARC`, and mail provider detection)
- **Decision-maker & owner discovery**
- **Agency site audit signals** (missing pixels, booking gaps, pitch angles, and one-line icebreakers)
- **$0 charge for leads without a website** (optional no-website lead detection)

---

## 1. n8n Quick Start (60 Seconds)

1. Download or copy [`n8n-workflow.json`](./n8n-workflow.json).
2. In n8n, open a new workflow → click the **⋯ menu → Import from File / URL**.
3. Open the **Run Apify Lead Enricher** HTTP Request node and replace `YOUR_APIFY_API_TOKEN` with your Apify token (`https://console.apify.com/settings/integrations`).
4. Click **Test workflow** — connect Google Sheets, Instantly, Smartlead, or HubSpot after the **Format Outreach Leads** node.

---

## 2. Clay HTTP API Setup

1. In your Clay table, add an **HTTP API** enrichment column.
2. Copy the `endpoint`, `headers`, and `body` from [`clay-http-config.json`](./clay-http-config.json).
3. Map `{{Website}}` to your domain/URL column and paste your Apify API token in the `Authorization` header.
4. Extract output columns like `primaryEmail`, `primaryEmailStatus`, `mailProvider`, `primaryDecisionMaker`, `opportunityScore`, and `oneLineIcebreaker`.

---

## 3. Claude / Cursor / ChatGPT (Apify MCP)

Use this Actor directly inside AI agents via Apify's official MCP server:

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "pulsefetch/maps-domain-outreach-enricher"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
