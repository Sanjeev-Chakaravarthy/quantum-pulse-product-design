# Quantum Pulse: High-Frequency Financial Data Density Engine

**INFOTACT SOLUTIONS • UI/UX PRODUCT DESIGN DELIVERABLE**  
**Phase 1 Specification — User Research, Information Architecture, Wireframe Blueprints & Design Tokens**

| Field | Detail |
|---|---|
| **Prepared By** | Sanjeev MS (Design Associate L1. Intern) |
| **Reference No.** | `ITS/UIUX/1164` |
| **Domain** | UI/UX Design |
| **Project Window** | 10 Nov 2026 – 10 Dec 2026 |
| **Target Scope** | 10-Screen Enterprise Terminal (`1440×900`) |
| **Document Date** | 25 November 2026 |

---

> **Core Architectural Objective:** High-frequency trading and telemetry interfaces fail when every metric competes at equal visual weight. Quantum Pulse resolves extreme data density through strict luminance layering, OpenType tabular numerals (`tnum`) to eliminate horizontal tick jitter, and progressive disclosure drawers that preserve sub-second scan paths.

---

## 1. User Personas & Operational Workflows

Field workflow analysis identified three distinct operator profiles interacting with high-frequency financial telemetry. Each persona dictates specific visual density thresholds, latency tolerances, and interaction safeguards across the 10-screen architecture.

| Operator Persona | Primary Operational Goal | Critical Pain Points | Mapped Screens |
|---|---|---|---|
| **Rohan (26)**<br>Intraday Derivatives Trader | Identify liquidity imbalances and bid-ask spread shifts in milliseconds and execute orders without misclicks. | Horizontal number jitter during rapid price ticks; modal alerts obstructing live order rows; multi-click order entry friction. | Screens 01, 02, 03, 04, 09 |
| **Ananya (28)**<br>Quantitative & Microstructure Analyst | Compare multi-asset tick behavior, cross-venue liquidity, and correlation divergences across synchronized timeframes. | Disconnected chart tabs break time synchronization; dense matrices lack visual grouping and rapid threshold filtering. | Screens 05, 07, 08, 09 |
| **Vikram (31)**<br>Risk & Execution Telemetry Monitor | Monitor real-time margin utilization, portfolio exposure, feed latency (`ms`), and anomaly triggers continuously. | Buried margin warnings during volatility bursts; ambiguous distinction between stale feeds and active ticks; alert fatigue. | Screens 04, 06, 08, 10 |

---

## 2. Information Architecture (10-Screen Taxonomy)

The application is structured around a persistent `1440 × 900 px` desktop terminal shell housing ten specialized views grouped into three functional modules. Shared navigation and telemetry remain anchored at all times to eliminate context-switching overhead.

### Quantum Pulse Terminal Shell (`1440 × 900` Desktop Grid • `8 px` Spatial Unit • `4 px` Radius)

#### Persistent Chrome Regions
- **Top Telemetry Ribbon (`40 px`):** Brand mark, active instrument switcher, WebSocket ping pill (`ms`), tick throughput (`ticks/s`), UTC/IST clock, and command palette trigger (`Cmd+K`).
- **Left Module Rail (`56 px` + `240 px` Drawer):** Grouped navigation across Modules 1–3 plus a collapsible live multi-asset watchlist drawer.
- **Bottom Status Strip (`28 px`):** Working order counter, live margin utilization bar, failover state indicator, and active density mode badge.

#### Module 1: Core Execution & Market Microstructure (Screens 01–05)
- **01 · Pulse Command Overview:** Unified primary workspace combining watchlist, tick chart, compact order book, and quick execution ticket.
- **02 · Live Order Book & Level 2/3 Market Depth:** Split/ladder bid-ask book, cumulative liquidity depth bars, live spread badge, and depth-of-market heatmap.
- **03 · High-Speed Execution Ticket & Smart Routing:** Market, Limit, Stop-Limit, and TWAP modes with real-time slippage, margin preview, and keyboard shortcuts.
- **04 · Execution Telemetry & Live Trade Blotter:** Filterable working/partial/filled order table with expandable hop-by-hop latency drawers.
- **05 · Multi-Chart Technical & Microstructure Workspace:** Synchronized multi-pane grid (`2×1`, `2×2`, `3-Pane`) with global crosshair lock and VWAP overlays.

#### Module 2: Risk, Correlation & Anomaly Intelligence (Screens 06–08)
- **06 · Portfolio Exposure & Real-Time Risk Matrix:** Realized/unrealized P&L summary, asset/sector concentration breakdown, and drawdown/margin gauges.
- **07 · Cross-Asset Correlation & Liquidity Matrix:** Color-encoded `-1.00` to `+1.00` correlation grid, spread-divergence scanner, and venue depth comparison.
- **08 · Anomaly Detection & Smart Alert Rule Builder:** Visual condition builder (spread, volume spike, latency) with non-intrusive top-ribbon alert routing.

#### Module 3: Density Controls & System Configuration (Screens 09–10)
- **09 · Workspace Layout Customizer & Density Presets:** Modular snap-grid editor, global density switcher (Compact, Standard, Ultra-Dense), and saved workspace profiles.
- **10 · Data Feed Connections, Latency Thresholds & Preferences:** Stream health monitors (Connected, Degraded, Stale), live/simulated mode toggle, hotkeys, and contrast settings.

---

## 3. Low-Fidelity Wireframe Specifications (Screens 01–10)

Each screen follows deterministic spatial proportions so structural hierarchy is validated before high-fidelity visual tokens are applied.

| Screen ID & Title | Grid Allocation & Spatial Layout | Primary Data Fields & Controls |
|---|---|---|
| **01 · Pulse Command Overview** | Left watchlist (`240 px`); Center-top primary chart (`62%`); Center-bottom compact blotter; Right split book + order ticket (`38%`). | Symbol, Last Price, % Delta, mini sparkline, timeframe pills (`1s` – `1h`), volume histogram, bid/ask top-5 rows. |
| **02 · Live Order Book & Depth** | Left/Center order ladder (`65%`) with pinned center spread divider; Right depth heatmap & imbalance meter (`35%`). | Price, Size, Cumulative Total, horizontal depth bar, spread (`bps` & tick delta), bid/ask volume ratio bar. |
| **03 · High-Speed Execution Ticket** | Focused centered/docked ticket card (`420 px`) flanked by live top-of-book quote and position margin summary. | BUY/SELL toggle, Market/Limit/Stop-Limit/TWAP tabs, Qty + `25%/50%/100%` chips, slippage guard, hotkey hints. |
| **04 · Execution Telemetry Blotter** | Top filter bar (`44 px`); Full-width high-density table (`65%` height); Bottom/slide-over execution trace drawer (`35%`). | Order ID, Timestamp (`ms`), Side, Type, Qty, Avg Fill, Slippage, Latency (`ms`), hop trace (UI → Router → Venue). |
| **05 · Multi-Chart Workspace** | Top synchronization toolbar (`40 px`); Modular `2×2` or `3-Pane` chart grid with equal-weight headers. | Sync Crosshair switch, VWAP/EMA/Volume Profile toggles, per-pane symbol selector, OHLCV + tick delta readout. |
| **06 · Portfolio Risk Matrix** | Top 5-metric KPI strip (`72 px`); Left asset exposure table (`58%`); Right margin & drawdown gauge stack (`42%`). | Net Liquidation, Unrealized/Realized P&L, Margin Used %, Intraday Drawdown %, position concentration bars. |
| **07 · Correlation & Liquidity** | Left/Main symmetric correlation matrix (`60%`); Right venue liquidity comparison & divergence feed (`40%`). | Pairwise Pearson coefficients (`-1.00` to `+1.00`), lookback window selector, venue bid/ask depth, spread delta. |
| **08 · Anomaly & Alert Builder** | Left rule configuration form (`45%`); Right active rule toggles & chronological anomaly log (`55%`). | Condition dropdowns (`Spread > X`, `Volume > Y%`, `Ping > Z ms`), cooldown timer, non-blocking ribbon preview. |
| **09 · Layout Customizer** | Top preset & density bar (`48 px`); Interactive 12-column snap-grid wireframe canvas with widget palette. | Compact/Standard/Ultra-Dense mode switch, saved presets (Scalping, Risk Monitor, Audit), pane lock toggles. |
| **10 · Data Feeds & Preferences** | Top 2×2 WebSocket feed status card grid; Lower two-column latency threshold and ergonomics panel. | Feed health badges (Connected/Degraded/Stale), live/simulated toggle, warning/critical ping sliders, hotkey map. |

---

## 4. Figma Dark-Mode Design Token Library

All visual styles are tokenized into two Figma Variable collections—**Color & Typography** and **Spacing & Density**—enabling instant density switching across all 10 frames without manual overrides.

### 4.1 Surface, Border & Semantic Color Tokens

| Token Name | Hex / Opacity Value | Functional Role & Contrast Rationale |
|---|---|---|
| `surface/canvas` | `#070B10` | Deepest terminal backdrop establishing crisp spatial separation between modular panes. |
| `surface/panel` | `#0D131C` | Primary widget container surface for Order Book, Charts, Blotter, and Risk cards. |
| `surface/elevated` | `#141D2B` | Hovered table rows, active dropdown menus, slide-over drawers, and focused ticket cards. |
| `surface/sunken` | `#090E15` | Recessed numeric input fields, search bars, and gauge tracks. |
| `border/subtle` | `#1A2433` (`1 px`) | Internal table row dividers and micro-grid hairlines without high-glare contrast. |
| `border/strong` | `#273549` (`1 px`) | Outer widget boundaries, sticky table headers, and active input outlines. |
| `text/primary` | `#E6EDF5` | Primary live price figures, active headings, and selected controls (>13:1 contrast on panel). |
| `text/secondary` | `#8B9BB0` | Table column headers, timestamps, axis ticks, and secondary metadata (>6.5:1 contrast). |
| `text/muted` | `#56657A` | Unit suffixes (`ms`, `bps`), disabled controls, and inactive placeholders. |
| `status/bid` | `#10B981` (`14% fill`) | Buy orders, positive P&L delta, healthy feed status, and horizontal bid depth bars. |
| `status/ask` | `#EF4444` (`14% fill`) | Sell orders, negative P&L delta, stale/error states, and horizontal ask depth bars. |
| `status/warning` | `#F59E0B` (`14% fill`) | Elevated feed latency (`>15 ms`), margin threshold warnings, and partial fill states. |
| `accent/primary` | `#38BDF8` | Active navigation indicators, synchronized chart crosshairs, and primary focus rings. |

### 4.2 Typography, Spacing & Row-Density Scale

All numerical telemetry enforces OpenType `tnum` (Tabular Figures) so fixed-width digits align vertically and remain stationary during sub-second updates.

| Token / Style Name | Font / Dimension Spec | Application Rule |
|---|---|---|
| `mono/kpi-lg` | `JetBrains Mono • 20/24 px • 600 • tnum` | Hero instrument quote, net portfolio P&L, and primary margin utilization readout. |
| `mono/table-md` | `JetBrains Mono • 12/16 px • 500 • tnum` | Order book prices/sizes, blotter fills, latency pills (`ms`), and correlation cells. |
| `mono/table-sm` | `JetBrains Mono • 11/14 px • 400 • tnum` | Cumulative depth totals, sub-second timestamps, and secondary spread ratios. |
| `ui/heading-sm` | `Inter • 13/18 px • 600` | Widget headers (Order Book, Execution Ticket, Risk Matrix) and drawer titles. |
| `ui/body-sm` | `Inter • 12/16 px • 500` | Tab labels, filter chips, form controls, rule builder conditions, and tooltips. |
| `ui/caption-xs` | `Inter • 11/14 px • 400` | Table column labels, status strip telemetry captions, and keyboard shortcut badges. |
| `density/row-height` | `22 px / 28 px / 36 px` | **22 px:** Ultra-Dense order book; **28 px:** Standard blotter & watchlist; **36 px:** Rule & feed cards. |
| `space & radius` | `4 / 8 / 12 / 16 px • 2 / 4 px` | 8 px inter-pane gutter, 12 px internal card padding, 4 px card radius, 2 px depth-bar radius. |
