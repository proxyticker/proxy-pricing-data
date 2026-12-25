# proxy-pricing-data

Open dataset of residential and rotating mobile (per GB) proxy pricing, published daily
by [ProxyTicker](https://proxyticker.com) — an independent price index for proxies. This
repository is a daily mirror of the data behind the site — residential coverage is
growing towards the whole residential proxy market, not stopping at today's list.

## Current prices

Residential proxies: list price per GB of the tier that applies at 50 GB a month, in USD — the
`headline_price` field of [`current.json`](current.json). It isn't what a buyer ends up
paying: minimum deposits and expiring traffic can push the real cost per GB higher. The
effective price at 5, 50, 500 and 1,000 GB a month, with its breakdown, is on
[proxyticker.com](https://proxyticker.com).

<!-- prices:start -->
<!-- generated_at: 2026-12-25T04:04:20Z -->

| Provider | List price, $/GB at 50 GB/month | Checked |
|---|---:|---|
| [Bright Data](https://proxyticker.com/providers/brightdata) | $7.00 | 2026-12-25 |
| [Byteful](https://proxyticker.com/providers/byteful) | $3.00 | 2026-12-25 |
| [CatProxies](https://proxyticker.com/providers/catproxies) | $1.50 | 2026-12-25 |
| [Databay](https://proxyticker.com/providers/databay) | $1.75 | 2026-12-25 |
| [DataImpulse](https://proxyticker.com/providers/dataimpulse) | $1.00 | 2026-12-25 |
| [Decodo](https://proxyticker.com/providers/decodo) | $3.00 | 2026-12-25 |
| [Evomi](https://proxyticker.com/providers/evomi) | $0.49 | 2026-12-25 |
| [FleetProxy](https://proxyticker.com/providers/fleetproxy) | $2.385 | 2026-12-25 |
| [Floppydata](https://proxyticker.com/providers/floppydata) | $1.00 | 2026-12-25 |
| [Froxy](https://proxyticker.com/providers/froxy) | $4.4286 | 2026-12-25 |
| [Geonix](https://proxyticker.com/providers/geonix) | $2.10 | 2026-12-25 |
| [Geonode](https://proxyticker.com/providers/geonode) | $0.693 | 2026-12-25 |
| [HProxy](https://proxyticker.com/providers/hproxy) | $1.25 | 2026-12-25 |
| [HydraProxy](https://proxyticker.com/providers/hydraproxy) | $3.50 | 2026-12-25 |
| [Infatica](https://proxyticker.com/providers/infatica) | $3.84 | 2026-12-25 |
| [IPOasis](https://proxyticker.com/providers/ipoasis) | $2.50 | 2026-12-25 |
| [IPRoyal](https://proxyticker.com/providers/iproyal) | $5.25 | 2026-12-25 |
| [MarsProxies](https://proxyticker.com/providers/marsproxies) | $3.493 | 2026-12-25 |
| [NodeMaven](https://proxyticker.com/providers/nodemaven) | $3.45 | 2026-12-25 |
| [Oxylabs](https://proxyticker.com/providers/oxylabs) | $4.00 | 2026-12-25 |
| [PacketStream](https://proxyticker.com/providers/packetstream) | $1.00 | 2026-12-25 |
| [Proxidize](https://proxyticker.com/providers/proxidize) | $1.00 | 2026-12-25 |
| [Proxmint](https://proxyticker.com/providers/proxmint) | $1.53 | 2026-12-25 |
| [Proxy-Cheap](https://proxyticker.com/providers/proxy-cheap) | $1.20 | 2026-12-25 |
| [proxy.monster](https://proxyticker.com/providers/proxy-monster) | $2.75 | 2026-12-25 |
| [Proxy-Seller](https://proxyticker.com/providers/proxy-seller) | $2.50 | 2026-12-25 |
| [Proxy302](https://proxyticker.com/providers/proxy302) | $1.42 | 2026-12-25 |
| [ProxyEmpire](https://proxyticker.com/providers/proxyempire) | $5.3571 | 2026-12-25 |
| [ProxyScrape](https://proxyticker.com/providers/proxyscrape) | $2.65 | 2026-12-25 |
| [ProxyShare](https://proxyticker.com/providers/proxyshare) | $0.90 | 2026-12-25 |
| [PSB Proxy](https://proxyticker.com/providers/psb-proxy) | $1.35 | 2026-12-25 |
| [QuanticData](https://proxyticker.com/providers/quanticdata) | $1.00 | 2026-12-25 |
| [RapidProxy](https://proxyticker.com/providers/rapidproxy) | $1.04 | 2026-12-25 |
| [Rayobyte](https://proxyticker.com/providers/rayobyte) | $2.00 | 2026-12-25 |
| [Shifter](https://proxyticker.com/providers/shifter) | $1.00 | 2026-12-25 |
| [SimplyNode](https://proxyticker.com/providers/simplynode) | $3.25 | 2026-12-25 |
| [SOAX](https://proxyticker.com/providers/soax) | $3.00 | 2026-12-25 |
| [Thordata](https://proxyticker.com/providers/thordata) | $1.50 | 2026-12-25 |
| [Webshare](https://proxyticker.com/providers/webshare) | $2.45 | 2026-12-25 |

Last updated 2026-12-25 (prices last changed 2026-12-22) · [CC BY 4.0](LICENSE)

<!-- prices:end -->

Field reference, license details and how to cite:
[proxyticker.com/data](https://proxyticker.com/data).

This repository is intentionally data-only: no scraper code, no application logic, just
the machine-readable snapshot behind the site.
`.github/workflows/publish.yml` only copies the published files from the API, including
the ready-made price tables in this README — no scraping or application code lives here. Every
provider tracked on the site is included here with its list price at 50 GB — nothing is filtered out to make the numbers look
better. Deeper data (effective price with its full breakdown, tiers, historical charts,
provider comparisons) lives on [proxyticker.com](https://proxyticker.com).

## Mobile proxies

Rotating mobile proxies priced per GB, in the same terms as above: list price per GB of
the tier that applies at 50 GB a month, in USD — the `headline_price` field of
[`current-mobile.json`](current-mobile.json). Dedicated mobile proxies sold per port or
per day are not covered.

<!-- prices-mobile:start -->
<!-- generated_at: 2026-12-25T04:04:20Z -->

| Provider | List price, $/GB at 50 GB/month | Checked |
|---|---:|---|
| [CatProxies](https://proxyticker.com/mobile-proxies/catproxies) | $3.50 | 2026-12-25 |
| [DataImpulse](https://proxyticker.com/mobile-proxies/dataimpulse) | $2.00 | 2026-12-25 |
| [Evomi](https://proxyticker.com/mobile-proxies/evomi) | $3.40 | 2026-12-25 |
| [FleetProxy](https://proxyticker.com/mobile-proxies/fleetproxy) | $3.06 | 2026-12-25 |
| [Froxy](https://proxyticker.com/mobile-proxies/froxy) | $6.00 | 2026-12-25 |
| [HProxy](https://proxyticker.com/mobile-proxies/hproxy) | $1.50 | 2026-12-25 |
| [Infatica](https://proxyticker.com/mobile-proxies/infatica) | $6.00 | 2026-12-25 |
| [IPOasis](https://proxyticker.com/mobile-proxies/ipoasis) | $2.59 | 2026-12-25 |
| [Proxidize](https://proxyticker.com/mobile-proxies/proxidize) | $2.00 | 2026-12-25 |
| [Proxy-Cheap](https://proxyticker.com/mobile-proxies/proxy-cheap) | $5.99 | 2026-12-25 |
| [ProxyEmpire](https://proxyticker.com/mobile-proxies/proxyempire) | $6.6667 | 2026-12-25 |
| [ProxyScrape](https://proxyticker.com/mobile-proxies/proxyscrape) | $2.65 | 2026-12-25 |
| [PSB Proxy](https://proxyticker.com/mobile-proxies/psb-proxy) | $2.70 | 2026-12-25 |
| [QuanticData](https://proxyticker.com/mobile-proxies/quanticdata) | $3.00 | 2026-12-25 |
| [SimplyNode](https://proxyticker.com/mobile-proxies/simplynode) | $3.25 | 2026-12-25 |

Last updated 2026-12-25 (prices last changed 2026-12-19) · [CC BY 4.0](LICENSE)

<!-- prices-mobile:end -->

## Monthly reports

- [November 2026](https://proxyticker.com/reports/2026-11): how far the effective price at 5, 50, 500 and 1,000 GB a month sits above each provider's own "from" price. Aggregates: [`reports/2026-11.csv`](reports/2026-11.csv). Data as of 2026-11-10.

## Files

- **`current.json`** — current snapshot of list prices at 50 GB for every tracked residential provider.
  `headline_price` is the list price per GB of the tier that applies at 50 GB a month —
  not the provider's advertised "from" price, which usually requires hundreds or thousands
  of GB a month and isn't comparable across providers.
- **`current-mobile.json`** — the same snapshot for rotating mobile proxies priced per GB.
  Each provider carries `category: "mobile"` and `unit: "per_gb"`. It comes from the same
  collection run as `current.json` and has the same `generated_at`; if it can't be
  published for a day, the previous version stays in place and keeps its older
  `generated_at`.
- **`providers.json`** — the provider directory: names, slugs, and other static metadata
  that doesn't change with a daily price update.

All three files share the same envelope:

```json
{
  "generated_at": "2026-09-22T04:00:00Z",
  "data_changed_at": "2026-09-20T04:00:00Z",
  "license": "CC-BY-4.0",
  "attribution": "ProxyTicker, https://proxyticker.com",
  "providers": []
}
```

`generated_at` is when the file was written; `data_changed_at` is when the underlying data
last actually changed (so you can tell freshness from a file that's regenerated daily but
whose numbers didn't move).

## Provider status

Every provider in the JSON files carries a `status`:

- **`active`** — currently tracked; prices are checked daily and `headline_price`,
  `checked_at`, and `source_url` in `current.json` and `current-mobile.json` are populated.
- **`price_not_public`** — the provider no longer publishes pricing we can scrape (for
  example, quote-only or behind a login).
- **`rebranded`** — reserved for a future rename-in-place case (same `slug`, new
  `name`); not currently assigned to any provider.
- **`seized`** — taken down by law enforcement.
- **`defunct`** — no longer operating.

Only `active` providers with a price on record have `headline_price`/`checked_at`/
`source_url` set; for every other status those three fields are `null`. Providers are
never removed from these files when their status changes — the record stays, with an
updated `status`.

Staleness isn't a status: a provider can be `active` with a `checked_at` that's older
than usual if the last check failed or was skipped. Compare `checked_at` (or
`data_changed_at` for the whole file) against the current time to judge freshness
yourself.

## Update frequency

Prices are collected once a day at about 04:00 UTC and go live on the site straight away.
This repository mirrors that snapshot later the same day — usually by 12:00 UTC (GitHub
runs scheduled workflows with a delay). Use `generated_at` to see which collection a file
belongs to.

## License and attribution

This dataset is licensed under [Creative Commons Attribution 4.0 International
(CC BY 4.0)](LICENSE). You are free to share and adapt it for any purpose, including
commercially, as long as you give appropriate credit. When you use this data, please
attribute it as:

> Data from [ProxyTicker](https://proxyticker.com), licensed under CC BY 4.0.

## Usage examples

curl:

```bash
curl -s https://proxyticker.com/api/v1/current.json | jq .
curl -s https://proxyticker.com/api/v1/current-mobile.json | jq .
curl -s https://proxyticker.com/api/v1/providers.json | jq .
```

Python:

```python
import httpx

resp = httpx.get("https://proxyticker.com/api/v1/current.json")
data = resp.json()
print(data["attribution"], data["generated_at"])
for provider in data["providers"]:
    print(provider)
```

Mobile proxies, cheapest first:

```python
import httpx

resp = httpx.get("https://proxyticker.com/api/v1/current-mobile.json")
data = resp.json()
priced = [p for p in data["providers"] if p["headline_price"] is not None]
for provider in sorted(priced, key=lambda p: float(p["headline_price"])):
    print(provider["name"], provider["headline_price"])
```
