# Design System & Token Specification — Quantum Pulse

## 1. Visual Ergonomics & Dark-Mode Rationale
High-frequency traders monitor dense numeric feeds for 6–10 hours per session. Pure `#000000` backgrounds cause halation against bright text, while saturated neons induce eye strain. **Quantum Pulse** uses deep blue-slate surfaces (`#070B10` to `#141D2B`) with `1px` structural hairlines (`#1A2433`) to separate modules without heavy drop shadows.

## 2. Color Tokens
| Token | Hex | Usage |
|---|---|---|
| `--bg-canvas` | `#070B10` | Root application background & chart canvas |
| `--bg-panel` | `#0D131C` | Primary module containers, sidebars, cards |
| `--bg-elevated` | `#141D2B` | Active table rows, slide-over drawers, hover states |
| `--bg-sunken` | `#090E15` | Recessed numeric inputs & search bars |
| `--border-hairline` | `#1A2433` | 1px panel dividers & table row separators |
| `--border-strong` | `#273549` | Active input borders & focused cards |
| `--semantic-bid` | `#10B981` | Bid depth bars, Buy/Long actions, positive P&L |
| `--semantic-ask` | `#EF4444` | Ask depth bars, Sell/Short actions, critical risk zones |
| `--semantic-warn` | `#F59E0B` | Latency spikes, degraded feeds, `75%` margin warning |
| `--accent-primary` | `#38BDF8` | Active navigation rail state, VWAP overlay, snap guides |

## 3. Typography & Numeric Alignment
- **UI Labels & Headers:** `Inter` (`11px` uppercase tracked section headers, `12px–13px` body controls).
- **Financial & Telemetry Readouts:** `JetBrains Mono` with `tabular-nums` (`tnum`) enforced across all order books, blotters, clocks, and P&L cells to prevent horizontal digit jitter during `480+ ticks/s` updates.

## 4. Density Modes
- **Ultra-Dense (`22px–24px` row height):** Default scalping/execution mode maximizing visible order book levels.
- **Compact (`28px` row height):** Balanced density for multi-chart and correlation analysis.
- **Standard (`32px` row height):** Comfortable spacing for rule configuration and system preferences.
