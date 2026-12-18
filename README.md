# Crypto Impact Desk v2 — Binance · All Exchanges · Coinbase BTC Intelligence

Zero-lookahead, GitHub Pages-ready quantitative BTC & crypto terminal with **3 top exchange tabs** (`BINANCE`, `ALL`, `COINBASE`) and **5 numbered live institutional BTC metrics**:

## Top 3 Exchange Modes
1. **`BINANCE` Tab** — Direct Binance Spot (`BTCUSDT`) + Binance USD-M Perpetual (`BTCUSDT`) REST & WebSocket feeds:
   - **1. Open Interest** — Live & historical USD/BTC Open Interest Line Chart (`/futures/data/openInterestHist` + `/fapi/v1/openInterest`).
   - **2. Funding Rate** — 8H Funding Rate trajectory, APR, causal Z-score, and true Spot-Perp Mark-Index Basis (`markPrice - indexPrice`).
   - **3. CVD (Spot & Futures)** — Exact Dual Line Chart built from exchange `takerBuyBaseAssetVolume` (`2 * V_buy - V_total`) + live `aggTrade` WebSocket ticks.
   - **4. Liquidation Levels** — Unswept `100x / 50x / 25x / 10x` leverage liquidation price pools above/below spot + live Binance `btcusdt@forceOrder` stream.
   - **5. RSI** — Strictly causal Wilder 14-period RMA RSI Line Chart (`70 / 50 / 30` reference bands).
2. **`ALL` Tab** — Multi-exchange aggregated BTC intelligence combining live data across **Binance, Bybit, OKX, Coinbase, Bitget, Hyperliquid, Deribit, and Kraken** for the exact same **1–5** numbered metrics.
3. **`COINBASE` Tab** — Live **Coinbase `BTC-USD` Spot Price vs All Other Exchanges** price comparison matrix, spread in `$` and `bps`, and historical **Coinbase Premium Line Chart**.

## Deploy to GitHub Pages
1. Push this repository to GitHub (`main` branch).
2. Open **Settings → Pages** → Under **Build and deployment**, select **Deploy from a branch**, branch **`main`**, folder **`/docs`** (or `/ (root)` — both work automatically) and click **Save**.
3. Optional: Under **Actions**, enable workflows so `.github/workflows/sync_desk.yml` refreshes `docs/desk_snapshot.json` every 20 minutes.
