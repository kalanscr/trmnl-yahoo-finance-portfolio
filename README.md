# TRMNL Yahoo Portfolio

Your investment portfolio at a glance on a [TRMNL](https://trmnl.com) e-ink display, for stocks, ETFs, crypto or anything else on Yahoo Finance: total value, today's change, value over time and allocation, with prices from Yahoo Finance.

![ETF Portfolio plugin on an 800×480 TRMNL screen](docs/preview.png)

*Preview rendered from sample data.*

## Features

- **Portfolio value, today's change and total gain** (gain shows once you add a purchase price)
- **Line chart** of portfolio value over 1 month, 3 months, 6 months, 1 year or year to date
- **Bar chart** of allocation by holding
- **Holdings table** sorted by value, with price and today's % change; extra rows collapse into "and X more"
- **Forgiving holdings input:** type your ETFs the way you'd write them down
- **Clear errors:** unknown tickers and unreadable lines are listed on screen instead of silently showing $0
- **Works beyond the ASX:** US, NZX, LSE and TSX tickers via a default-exchange setting, or any Yahoo symbol with its suffix

## Install

### Option A: TRMNL web editor (no tools needed)

1. In TRMNL, go to **Plugins → Private Plugin → Add new** and name it "Yahoo Portfolio".
2. Set **Strategy** to *Polling*.
3. **Form fields:** open the custom fields (form builder) editor and paste the `custom_fields:` list from [`src/settings.yml`](src/settings.yml): everything under `custom_fields:`, without that key.
4. **Polling URL:** paste the whole `polling_url` block from [`src/settings.yml`](src/settings.yml), from `{%- liquid` down to the two `https://…` lines.
5. **Polling headers:** paste
   ```
   User-Agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36
   ```
6. Save, then open **Edit Markup** and paste [`src/full.liquid`](src/full.liquid) into the *Full* view.
7. Fill in your holdings in the plugin settings and click **Force Refresh**.

### Option B: trmnlp (command line)

With [trmnlp](https://github.com/usetrmnl/trmnlp), TRMNL's plugin dev tool:

```bash
git clone https://github.com/kalanscr/trmnl-yahoo-finance-portfolio.git
```

```bash
cd trmnl-yahoo-finance-portfolio
```

```bash
trmnlp serve
```

That previews it at http://localhost:4567, using the sample holdings in `.trmnlp.yml`. To upload it to your TRMNL account:

```bash
trmnlp login
```

```bash
trmnlp push
```

## Deploying from GitHub

`.github/workflows/trmnl.yml` uploads the plugin to TRMNL on every commit to `main`. To use it with your own copy:

1. Set `id:` at the top of `src/settings.yml` to your plugin's ID (the number in its TRMNL URL), or delete the line to create a new plugin.
2. In your repository, add a secret named `TRMNL_API_KEY` (Settings → Secrets and variables → Actions) containing your [TRMNL API key](https://trmnl.com/account/developer/edit).

## Entering holdings

One holding per line, or separated by commas or semicolons. All of these work:

| You type | Read as |
| --- | --- |
| `VGS 25` | 25 units of VGS.AX |
| `vgs:25` / `VGS=25` / `25 VGS` | 25 units of VGS.AX |
| `VGS.AX 25` | 25 units of VGS.AX (suffix kept) |
| `ASX:VAS 30 units` | 30 units of VAS.AX |
| `GHHF 40 @ 31.20` | 40 units bought at $31.20 (enables total gain) |
| `VGS 5  # DRP parcel` | adds 5 more units of VGS.AX; the comment is ignored |
| `IVV 10` with exchange "US" | 10 units of IVV |

Tickers without a suffix get the **Default exchange** suffix (`.AX` for the ASX). Tickers that already contain `.`, `-`, `^` or `=` are left alone, so `BTC-AUD` and `^AXJO` work too. Don't use thousands separators: write `1500`, not `1,500`.

## Settings

| Setting | Options | Default |
| --- | --- | --- |
| Holdings | free text, see above | (none) |
| Default exchange | ASX, US, NZX, LSE, TSX | ASX |
| Charts | Line and bar, Line, Bar, None | Line and bar |
| Line chart period | 1 month, 3 months, 6 months, 1 year, Year to date | 1 month |

## Mixing markets

All holdings are added together in their own currencies, with no conversion. A portfolio in one currency, such as all ASX or all US, is accurate. A mix of AUD and USD holdings is not. London (`.L`) prices are quoted in pence.

## How it works

The polling URL is a small Liquid template that reads your holdings and builds two requests to Yahoo Finance's `spark` endpoint:

- **`IDX_0`:** `range=1d` gives the current price and previous close (value and today's change).
- **`IDX_1`:** `range=<period>&interval=1d` gives daily closes for the line chart.

The line chart values each day as *that day's close × your current units*. It shows how your current holdings performed, not your actual historical balance: buys and sells during the period aren't modelled. If one ETF has a shorter price history, for example a recent listing, the chart starts from the first day every holding has data.

## Troubleshooting

- **"No data from Yahoo Finance":** Yahoo refused or rate-limited the request. Check that the User-Agent header is set, then wait and force a refresh.
- **"No price for: XYZ.AX":** Yahoo doesn't recognise the ticker. Check its spelling on [finance.yahoo.com](https://finance.yahoo.com) (e.g. `BGBL`, not `GBGL`).
- **No line chart:** to see what Yahoo returned, temporarily add `<pre>{{ IDX_1.spark.result[0].response[0] | json }}</pre>` to the markup.

## Disclaimer

This plugin uses Yahoo Finance's public but unofficial endpoints. They can change or rate-limit without notice, and prices may be delayed. It is not affiliated with Yahoo or TRMNL. The figures are informational only and are not financial advice.

## License

[MIT](LICENSE)
