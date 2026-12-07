# Quantum Pulse — High-Frequency Financial Data Density Engine

**Internship Track:** UI/UX & Product Design — Infotact Solutions  
**Project ID:** `ITS/UIUX/1164`  
**Designer:** Sanjeev M S (`Sanjeev-Chakaravarthy`)  
**Status:** Mid-Project Review Ready (10 High-Fidelity Screens + Clickable Figma Prototype)

---

## Overview
**Quantum Pulse** is a dark-mode institutional trading terminal engineered for sub-millisecond market telemetry, microstructure liquidity visualization, and low-latency order execution. The interface eliminates visual fatigue and horizontal digit jitter across high-frequency updates (`480+ ticks/s`) using strict tabular monospace typography, calibrated semantic color tokens, and a persistent multi-pane terminal shell.

---

## Core Design Specifications
- **Viewport & Grid:** `1440 × 900` desktop primary shell (`40px` top telemetry ribbon, `56px` left module rail, `240px` collapsible watchlist, `28px` bottom status bar) with three density presets: **Compact (`28px`)**, **Standard (`32px`)**, and **Ultra-Dense (`22px`)**.
- **Color Architecture:**
  - Canvas: `#070B10` | Surface Panels: `#0D131C` | Elevated Rows/Drawers: `#141D2B` | Hairline Borders: `#1A2433`
  - Bid / Buy / Positive: `#10B981` | Ask / Sell / Negative: `#EF4444` | Latency / Warning: `#F59E0B` | Active Accent: `#38BDF8`
- **Typography:** `Inter` (`11px–13px` UI labels) paired with `JetBrains Mono` (`font-variant-numeric: tabular-nums`) to keep rapidly updating prices, spreads, and millisecond timestamps locked in place.

---

## 10-Screen Terminal Architecture
| # | Module Name | Primary Function |
|---|---|---|
| **01** | **Pulse Command Overview** | Unified trading workspace with candlestick/VWAP chart, live L2 book, quick ticket, and compact blotter |
| **02** | **Live Order Book & Liquidity Depth Heatmap** | Level 2/3 split bid-ask ladder, spread/imbalance bar, cumulative depth mountain, and resting liquidity heatmap |
| **03** | **High-Speed Execution Ticket & Smart Routing** | Low-latency order entry (`B`/`S` hotkeys), TIF rules, slippage guard, pre-trade margin check, and non-blocking ribbon fills |
| **04** | **Execution Telemetry & Live Trade Blotter** | Filterable `24px` execution blotter with a 4-hop latency lifecycle drawer (`UI Dispatch -> Smart Router -> Venue Ack -> Fill`) |
| **05** | **Multi-Chart Technical & Microstructure Workspace** | Synchronized `2×2` multi-asset chart grid (`NIFTY FUT`, `BANKNIFTY FUT`, `BTC-PERP`, `ETH-PERP`) with shared crosshair & volume profile |
| **06** | **Portfolio Exposure & Real-Time Risk Matrix** | Net liquidation KPIs, sector/delta concentration matrix, VaR breakdown, and margin/drawdown threshold gauges (`75% WARN` / `90% CRIT`) |
| **07** | **Cross-Asset Correlation & Liquidity Matrix** | `7×7` rolling correlation heatmap (`-1.00` to `+1.00`), spread divergence alerts, and multi-venue latency comparison |
| **08** | **Anomaly Detection & Smart Alert Rule Builder** | Visual `IF / AND` condition rule builder with cooldown controls, non-intrusive ribbon preview, and triggered anomaly feed |
| **09** | **Workspace Layout Customizer & Density Presets** | `12-col × 6-row` snap-grid workspace builder with draggable widget zones and saved terminal presets |
| **10** | **Data Feed Connections, Latency Thresholds & Preferences** | Transport health cards (`Live` vs. `Simulated` stream), auto-failover latency sliders, and keyboard shortcut bindings |

---

## Repository Structure
- `docs/01-design-system-and-tokens.md` — Color system, typography rules, spacing scale, and component guidelines
- `docs/02-information-architecture-and-screens.md` — User personas, screen-by-screen functional specs, and prototype flows
- `docs/03-mid-review-project-report.md` — Complete Mid-Project Review report covering research, methodology, milestones, and next steps
- `exports/` — High-resolution `1440 × 900` UI renders for Screens `01` through `10`