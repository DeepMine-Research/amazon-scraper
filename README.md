# Amazon Search Scraper

Collect product listings and prices from Amazon search results. These examples call the hosted [Apify Actor](https://apify.com/deepmine/amazon-search-scraper) and return its default dataset as JSON.

<!-- price-sync: actor=deepmine/amazon-scraper -->
> **All-in price, checked December 21, 2026:** [Amazon Scraper](https://apify.com/deepmine/amazon-scraper) costs $0.25 on Free and $0.19 on Business per 1,000 products, offers, seller details and review previews included, with no start fee.
>
> For comparison, `junglee/Amazon-crawler` lists $5.00 on Free and $3.00 on Business per 1,000 results.
>
> The examples below use Amazon Search Scraper for keyword rank tracking. Use Amazon Scraper for product URLs, ASINs, Best Sellers lists and full product rows.
>
> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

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

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.ts`)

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

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 15, 2026:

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

USD per 1,000 events, checked on 2026-11-30 (UTC). Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/amazon-search-scraper/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Search result | $0.24 | $0.24 | $0.22 | $0.18 | $0.18 | $0.18 | Each product is charged once per run. A completed search run with no matching products delivers one no-results row at the standard result price. Ranking rows are free. |
| Sponsored results add-on | $0.79 | $0.79 | $0.79 | $0.79 | $0.79 | $0.79 | Only with Include sponsored results on: one per product in your dataset, on top of its search result price (results pages are read over residential IPs, where Amazon shows its ads). Never charged when the option is off. |

## MCP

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

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
