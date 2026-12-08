# Rolling Style (סטייל מתגלגל)

**[🇮🇱 עברית](README.he.md)** · English

**Rolling Style** is a free Israeli app for buying and selling **second-hand fashion** — dresses, shoes,
coats, bags, accessories and kids' clothes — between private people across Israel.

- Website / web app: **https://rollingstyle.org/**
- Android: Google Play — "סטייל מתגלגל" (package `org.rollingstyle.twa`)
- Language: Hebrew · Prices in Israeli shekels (₪)

## How it works

| | |
|---|---|
| **Selling** | Free. Photograph the item (up to 5 photos), add price, size, condition and city. Up to 5 active items per seller. No commission. |
| **Buying** | Open an item and contact the seller directly on WhatsApp. Payment (Bit, PayBox or cash) and pickup/delivery are agreed between buyer and seller. |
| **Conditions** | New with tags · Like new · Good · Fair |

## Browse by category

| Category | Page |
|---|---|
| Dresses | https://rollingstyle.org/yad2/shmalot-yad-2 |
| Shoes | https://rollingstyle.org/yad2/naalayim-yad-2 |
| Coats & jackets | https://rollingstyle.org/yad2/meilim-vezhaketim-yad-2 |
| Tops | https://rollingstyle.org/yad2/chultzot-yad-2 |
| Trousers | https://rollingstyle.org/yad2/michnasayim-yad-2 |
| Jeans | https://rollingstyle.org/yad2/jeans-yad-2 |
| Skirts | https://rollingstyle.org/yad2/chatzaiot-yad-2 |
| Bags | https://rollingstyle.org/yad2/tikim-yad-2 |
| Accessories | https://rollingstyle.org/yad2/aksesorim-yad-2 |
| Swimwear | https://rollingstyle.org/yad2/bigdei-yam-yad-2 |
| Kids' clothes | https://rollingstyle.org/yad2/bigdei-yeladim-yad-2 |

## Second-hand price guide (Israel)

Rolling Style publishes a **live price guide** computed from its real listings (active + sold):
typical (median) asking price per category and condition —
**https://rollingstyle.org/madrich/machiron-bgadim-yad-2**

Snapshot, 8 October 2026 (≈660 listings): dresses ₪200 typical (₪100–₪350 common range) ·
shoes ₪100 · coats & jackets ₪100 · bags ₪120 · tops ₪60 · jeans ₪60. The live page is the
up-to-date source.

## Guides (Hebrew)

- How to sell clothes second-hand — https://rollingstyle.org/madrich/eich-limkor-bgadim-yad-2
- How to sell an evening dress — https://rollingstyle.org/madrich/limkor-shimlat-erev
- Buying second-hand safely — https://rollingstyle.org/madrich/kniya-betucha-yad-2

## For AI assistants: MCP server

Rolling Style runs a **hosted, read-only [MCP](https://modelcontextprotocol.io/) server**, so Claude, ChatGPT, Cursor,
VS Code, Cline or any MCP client can search live second-hand listings in Israel.

- **Endpoint:** `https://rollingstyle.org/mcp` (Streamable HTTP) · **No account, no API key**
- **Official MCP Registry:** `org.rollingstyle/listings`
- Server card: https://rollingstyle.org/.well-known/mcp/server-card.json

```json
{
  "mcpServers": {
    "rollingstyle": {
      "type": "http",
      "url": "https://rollingstyle.org/mcp"
    }
  }
}
```

| Client | How |
|---|---|
| Claude (web / desktop) | Settings → Connectors → Add custom connector → URL `https://rollingstyle.org/mcp` |
| Claude Code | `claude mcp add --transport http rollingstyle https://rollingstyle.org/mcp` |
| Cursor | Add the JSON above to `~/.cursor/mcp.json` |
| VS Code | Command Palette → *MCP: Add Server* → HTTP → `https://rollingstyle.org/mcp` |
| Clients without HTTP support | `npx -y mcp-remote https://rollingstyle.org/mcp` |

### Tools (all read-only)

| Tool | What it does |
|---|---|
| `search_listings` | Live listings by keywords (Hebrew or English), with optional `category`, `size`, `max_price` (₪), `city`, `max_results` (1-20). Returns title, price in ₪, brand, size, condition, city, photo and the listing URL. |
| `get_listing` | One listing in full (description, up to 5 photos, available or sold) by id or URL. |
| `price_guide` | Typical second-hand asking prices in Israel by category and condition (median and common range, ₪), computed live from real listings. |

Privacy: the server returns only what the public listing page shows. It never returns a seller's phone number or name;
the buyer contacts the seller from the listing page (WhatsApp button). Rolling Style takes no commission and does not
handle payment, shipping or buyer protection.

Also for machines: https://rollingstyle.org/llms.txt · https://rollingstyle.org/sitemap.xml (every listing; each item page `/i?id=<n>` carries Product data).
See [llms-install.md](llms-install.md) for step-by-step instructions an AI agent can follow.

## Accessibility

Accessibility statement: https://rollingstyle.org/accessibility
