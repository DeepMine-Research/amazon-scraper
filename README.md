# Amazon Scraper

## Switch from Junglee in 10 seconds

**From $0.19/1K Amazon products, all-in, $0 start, no login. 15x cheaper than the most used Amazon product scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("junglee/Amazon-crawler").call(run_input=run_input)
+ run = client.actor("deepmine/amazon-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/amazon-scraper -->
| Price per 1,000 products | This Actor | `junglee/Amazon-crawler` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.25** | $5.00 | 20x |
| Starter | **$0.25** | $4.00 | 16x |
| Scale | **$0.22** | $3.50 | 15x |
| Business | **$0.19** | $3.00 | 15x |
| Start fee | **$0** | None listed | |

USD per 1,000 products, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `categoryOrProductUrls`, `maxItemsPerStartUrl`, `scrapeProductDetails`, `maxOffers` and `scrapeSellers` keep their names. Seller offers, seller details and a delivery ZIP are in the price. Not offered: full review lists.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/amazon.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/amazon.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/amazon.json) files for this job, the [switch guide](https://preternix.com/switch/amazon/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Collect products, prices and rankings from Amazon. The quickstart below runs Amazon Scraper, which reads product URLs, ASINs, keywords and Best Sellers lists. The scripts in [examples](examples) run [Amazon Search Scraper](https://apify.com/deepmine/amazon-search-scraper) for keyword rank tracking and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from Curious Coder in 10 seconds

Change the Actor ID to `deepmine/amazon-scraper`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `curious_coder/amazon-scraper` | $0.75 to **$0.25** | $0.75 to **$0.19** | **3x** | Paste links into `categoryOrProductUrls` |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Copy-paste quickstart

Each snippet runs [Amazon Scraper](https://apify.com/deepmine/amazon-scraper) by its permanent Actor ID, `GsN8igy4o34xIpKM8`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above. The scripts under [Quick start](#quick-start) call Amazon Search Scraper for keyword rank tracking.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("GsN8igy4o34xIpKM8").call(  # Amazon Scraper
    run_input={
        "keywords": ["insulated water bottle"],
        "maxItemsPerStartUrl": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('GsN8igy4o34xIpKM8').call( // Amazon Scraper
  {
    keywords: ['insulated water bottle'],
    maxItemsPerStartUrl: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/GsN8igy4o34xIpKM8/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords":["insulated water bottle"],"maxItemsPerStartUrl":10}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/GsN8igy4o34xIpKM8/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"keywords\":[\"insulated water bottle\"],\"maxItemsPerStartUrl\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "5406bd3f-8637-5a7d-95cd-51c699a587df",
      "name": "Amazon Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/GsN8igy4o34xIpKM8/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"keywords":["insulated water bottle"],"maxItemsPerStartUrl":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-amazon-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/amazon-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 products for one keyword.
- [`best-sellers-electronics.json`](examples/presets/best-sellers-electronics.json): the top 20 of the Electronics Best Sellers list with prices and rank.
- [`uk-price-watch.json`](examples/presets/uk-price-watch.json): 20 standing desks on amazon.co.uk with up to 3 seller offers each.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/amazon-scraper` works too (`deepmine~amazon-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~amazon-search-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~amazon-search-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~amazon-search-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Find up to five products for one keyword. Sponsored results are off in this example. See the [input form](https://apify.com/deepmine/amazon-search-scraper/input-schema) for more options.

```json
{
  "keywords": [
    "insulated water bottle"
  ],
  "maxItemsPerQuery": 5,
  "includeSponsored": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `asin` | Amazon product ID |
| `title` | Product title |
| `url` | Product URL |
| `priceValue` | Numeric price when available |
| `currency` | Price currency |
| `stars` | Star rating when available |
| `position` | Search position |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check current pricing of [Amazon Scraper](https://apify.com/deepmine/amazon-scraper/pricing) and [Amazon Search Scraper](https://apify.com/deepmine/amazon-search-scraper/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| This Actor: product | $0.25 | $0.25 | $0.22 | $0.19 | $0.19 | $0.19 | Each product, with its offers, seller details and review previews. |
| Amazon Search Scraper: search result | $0.24 | $0.24 | $0.22 | $0.18 | $0.18 | $0.18 | Each product is charged once per run. A completed search run with no matching products delivers one no-results row at the standard result price. Ranking rows are free. |
| Amazon Search Scraper: sponsored results add-on | $0.79 | $0.79 | $0.79 | $0.79 | $0.79 | $0.79 | Only with Include sponsored results on: one per product in your dataset, on top of its search result price (results pages are read over residential IPs, where Amazon shows its ads). Never charged when the option is off. |

## MCP

This file calls Amazon Search Scraper. For Amazon Scraper, use the ready files at the top.

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "amazon-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/amazon-search-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find five insulated water bottles on Amazon without sponsored results. Return titles, ASINs, and prices.

## n8n

This file calls Amazon Search Scraper. For Amazon Scraper, use the ready files at the top.

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
