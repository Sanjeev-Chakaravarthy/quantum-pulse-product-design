# Information Architecture & Prototype Flows — Quantum Pulse

## 1. Target User Personas
1. **Intraday Scalper / Discretionary Derivatives Trader:** Needs instant L2 order book visibility, one-key order routing (`B` / `S`), and zero-blocking fill confirmations.
2. **Quantitative / Cross-Asset Execution Trader:** Monitors multi-venue spread divergence, slippage in basis points (`bps`), and 4-hop execution latency (`UI -> Router -> Venue -> Fill`).
3. **Portfolio & Risk Manager:** Tracks real-time net liquidation, sector concentration, Value at Risk (`VaR 99%`), and intraday drawdown limits (`75% WARN` / `90% HALT`).

## 2. Persistent Shell Architecture (`1440 × 900`)
- **Top Telemetry Ribbon (`40px`):** Brand mark (`QP`), active instrument switcher (`NIFTY` / `BTC-PERP`), live price & `%` delta, global command search (`Cmd+K`), live latency pill (`1.4 ms`), tick velocity (`480/s`), and dual `UTC | IST` clocks.
- **Left Module Rail (`56px`):** Persistent vertical navigation across Modules `01–09`, sidebar collapse toggle, and Module `10` Settings gear pinned at the bottom.
- **Collapsible Watchlist (`240px`):** 8-instrument live ticker list (`NIFTY`, `BTC-PERP`, `ETH-PERP`, `BANKNIFTY`, `SOL-PERP`, `RELIANCE`, `HDFCBANK`, `ES1!`) with inline sparklines.
- **Bottom Status Strip (`28px`):** Active open orders counter, margin utilization bar, feed health indicator (`NSE + BINANCE L2 · CONNECTED`), and active density badge.

## 3. Interactive Figma Prototype Flows (`Flow 1`)
- **Global Rail Navigation:** Clicking any module icon (`01`–`09`) or the Settings gear (`10`) transitions via `On Click -> Navigate to (Instant)` while preserving shell continuity.
- **Overview -> Detailed Telemetry (`01 -> 04`):** Clicking `Full Telemetry ->` in the compact blotter opens the full execution audit table and 4-hop latency lifecycle drawer.
- **Overview -> Dedicated Execution (`01 -> 03`):** Clicking the quick order CTA opens the full High-Speed Execution Ticket with pre-trade margin and slippage guards.
- **Anomaly Alert -> Order Book (`08 -> 02`):** Clicking `Jump to Book ->` on a triggered spread spike jumps directly to the Level 2/3 Order Book & Liquidity Depth Heatmap.
