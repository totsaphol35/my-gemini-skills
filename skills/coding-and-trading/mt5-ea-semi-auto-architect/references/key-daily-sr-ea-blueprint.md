# Key Daily S/R Semi-Auto Scalper EA (v1.03) - Detailed Technical Reference

Source analyzed: `คู่มือการใช้งาน_KeyDailySR_SemiAutoEA_v1.03.pdf` (21 pages) for `KeyDailySR_SemiAutoEA.mq5` (v1.03, MetaTrader 5).
Folder inventory observed in `EA SEMI AUTO`: `KeyDailySR_SemiAutoEA.mq5`, `คู่มือการใช้งาน_KeyDailySR_SemiAutoEA_v1.03.pdf`, `SmartPullbackBounceEA.mq5`, `SmartPullbackBounceEA1.02.mq5`, `SmartPullbackBounceEA1.03.mq5`, `SmartPullbackBounceScalper.mq5`, `SmartPullbackBounceScalper_v1_20.mq5`, `SmartPullbackBounceScalper_v1_30.mq5`, `SmartStructuralScalper_EA.mq5`, `SSPB_Scalper_EA.mq5`. (Only the PDF manual was readable via Drive text extraction; `.mq5` files require direct upload or `.txt` copy for source-level inspection.)

---

## 1. System Architecture Overview

Single-file MT5 Expert Advisor combining two tightly coupled engines:

1. **Embedded 2-Stage Indicator (`Key Daily S/R`):** Constructs multi-timeframe daily/weekly/session S/R zones and monitors price approaching qualified zones across two stages: `PRE_ALERT` (early bias warning) and `CONFIRMED_BOUNCE` (closed-candle pattern confirmation).
2. **Basket Scalper & Recovery Manager:** Groups trades per side (BUY basket and SELL basket) by symbol and Magic Number. Tracks net basket profit (`profit + swap - estimated commission`), manages money/points/zone SL, mirrors stops to server-side orders, runs profit-only Predictive Early Exit, and manages FIX or SMART averaging recovery.

Account compatibility: Supports both **Hedging** (concurrent BUY/SELL baskets allowed when `InpAllowHedgeBoth = true` in AUTO) and **Netting** (single direction per symbol; opposite-side opening is blocked until closed).

---

## 2. Embedded Indicator: Zone Building & 2-Stage Signal Engine

### 2.1 Zone Construction & Scoring

Candidate price levels and default weights:

| Level Source | Default Weight |
| :--- | :---: |
| Previous Day High / Low (`D1 PDH / PDL`) | 3.0 |
| Previous Week High / Low (`W1 PWH / PWL`, if `InpUseWeekly`) | 3.0 |
| Today Daily Open (`D1 DO`) / Previous Daily Open (`D1 PDO`) | 1.5 / 1.0 |
| Confirmed Swings `D1 / H4 / H1` (`InpSwingD1/H4/H1` = 2 / 3 / 4) | 2.0 / 1.5 / 1.0 |
| Latest Asian (`0-8`) & London (`8-16`) Session High / Low (`InpUseSessions`) | 1.0 |

- **Clustering:** Levels within `InpClusterATR * ATR` (`0.35 * ATR` on `InpZoneATRTF = PERIOD_H4`, period `14`) merge into one zone.
- **Zone Width:** Clustered range expanded by `InpZoneWidthMult * ATR` (`0.25 * ATR`) on both sides.
- **Zone Score:** `Sum(weights) + (H1 reaction touch count * InpTouchWeight)` where `InpTouchWeight = 1.0`.
- **Qualification:** Score `>= InpMinScore` (`3.0`) AND touches `>= InpMinTouches` (`1`), unless `InpAnchorsBypass = true` (daily anchors bypass touch count).
- **Retention & Refresh:** Keep at most `InpMaxZones` (`8`) nearest zones within `InpMaxDistATR * ATR` (`8.0 * ATR`). Rebuilt every new bar and every `InpRefreshSec` (`300s`).
- **Dynamic Role:** Determined by closes over the prior `InpApproachBars` (`6`): below zone -> Resistance, above zone -> Support; if inside zone, compare against midpoint.

### 2.2 Stage 1: `PRE_ALERT` & 7-Point Bias / Confluence Rubric

Checked every tick when price is within `InpProxATR * ATR` (`0.75 * ATR`) or `InpProxPoints` (`300`) and has not breached beyond `InpMaxSweepATR * ATR` (`0.30 * ATR`). Triggers when Bias `>= InpMinPreBias` (`2`), with cooldown `InpPreCooldownMin` (`60 min`) per zone/direction.

| Component | Tag | Points |
| :--- | :--- | :---: |
| Proximity to qualified zone (base) | Base | +1 |
| Contracting candles (latest bar `< 0.7 ATR` or 3 shrinking bars) | `SMALL_CANDLES` | +1 |
| Momentum fading (RSI + MACD histogram weakening into zone) | `MOM_FADE` | +1 |
| RSI or MACD divergence near zone (`InpDivLookback = 40`) | `RSI_DIV` / `MACD_DIV` | +2 |
| Liquidity level (session H/L or equal highs/lows) | `LIQ` | +1 |
| Strong zone (`Zone Score >= InpStrongScore`, default `6.0`) | `STRONG_ZONE` | +1 |
| **Maximum Total** | | **7** |

### 2.3 Stage 2: `CONFIRMED_BOUNCE`

Evaluated on closed bar (`InpRequireClosed = true`) requiring at least `InpMinConfirm` (`1`) of 4 patterns:

1. **Pin Bar (`InpUsePin`):** Zone-side wick `>= InpPinWickRatio` (`2.0`) times body AND `>= 40%` of total bar range; close inside opposite 40% of bar; sweep does not exceed `InpMaxSweepATR`.
2. **Engulfing (`InpUseEngulf`):** Opposite-color candle fully engulfing prior candle body, with either candle touching the zone.
3. **Sweep & Reclaim (`InpUseSweep`):** Wick pierces zone boundary by at most `InpMaxSweepATR * ATR`, closes back inside zone, wick `>= 35%` of total bar range.
4. **Micro Structure Shift (`InpUseMicro`):** Price touched zone recently and latest candle closes in bounce direction beyond the low (at resistance) or high (at support) of prior `InpMicroBars` (`3`).

Cooldown per zone: `InpConfCooldownBars` (`3` bars). Panel holds `CONF_UP/CONF_DOWN` state for `InpStateHoldBars` (`5` bars).

---

## 3. Modes, Execution & Control Panel

- **3 Operating Modes:**
  - `MANUAL`: User opens and recovers manually; EA still handles Basket TP/SL, Early Exit, Server Stops, and signal alerts.
  - `SEMI` (default `OPM_SEMI`): User opens first trade (via panel or terminal if `InpManageMagic0 = true`); EA handles recovery, TP/SL, and Early Exit.
  - `AUTO`: EA enters automatically when `ENTRY_CONFIRMED` clears `InpMinConfluence` (`2`) or `ENTRY_PRE_OR_CONF` clears `InpPreEntryMinBias` (`4`), within `InpSignalExpireBars` (`2`) bars.
- **Lot Sizing:** `LOT_FIXED` (`InpFixedLot = 0.01`) or `LOT_BALANCE` (`InpFixedLot * Balance / InpLotPerBalance`, default `1000`, capped by `InpMaxLot`).
- **Interactive Panel (13 status rows + buttons/inputs):** Refreshes every `0.5s` (Visual Mode only in Tester). Saves UI edits to terminal GlobalVariables; changing `InpStartMode` in Inputs overrides saved mode.
- **Order Resilience:** `InpSlippage = 30`, `InpMaxRetry = 4`, `InpRetryDelayMs = 200` (scaled by attempt), auto-fallback filling modes (`FOK`/`IOC`/`RETURN`), and duplicate-order verification after timeout.

---

## 4. Recovery (Averaging) System

Active in `SEMI` and `AUTO` when `RECOVERY ON`.

- **Step Calculation:** `step = baseStep * (InpRecStepMult ^ (Level - 1))` where `baseStep` is `InpRecStepATR * ChartATR` (`1.0 ATR`) or `InpRecStepPoints` (`300 pts`), `InpRecStepMult = 1.2`, floored at `max(3 * spread, 10 * tick_size)`.
- **Additional Recovery Gates:** `Level < InpMaxLevels` (`6`), total lots `<= InpMaxTotalLots`, minimum interval `InpRecMinIntervalSec` (`5s`), optional same-color closed candle (`InpRecWaitCandle = true`), spread filter, news filter (if `InpNewsBlockRecovery = true`), and not HALTed.
- **Lot Modes:**
  - `REC_FIX`: Fixed lot `InpRecFixLot` (`0.01`, or `0` = match initial lot).
  - `REC_SMART`: Sizes recovery lot so basket reaches TP on a retracement of `InpSmartRetraceFrac * step` (`0.5`), clamped to `[InpSmartMinMult, InpSmartMaxMult]` (`1.0x` to `2.0x`) of previous lot, scaled down up to 50% when current ATR exceeds average ATR, and scaled down as drawdown approaches `InpSoftDDPct` (`10%`).
- **Hard Risk Caps (both FIX and SMART):**
  - Stress test: Projected basket loss if price moves `InpStressATR * ATR` (`3.0 ATR`) against position must not exceed `InpMaxStressPct` (`25%`) of Equity (`0` = disabled).
  - Margin floor: Post-trade Margin Level must remain `>= InpMinMarginLevel` (`400%`).

---

## 5. Basket TP/SL, Server Stops & Predictive Early Exit

- **Basket TP:** `InpTPMoney` (`3.0` account currency; `0` = off). For `Level >= 2`, multiplied by `InpTPAfterRecMult` (`1.0`, e.g., `0.5` to exit faster after recovery).
- **Basket SL (4 modes via `InpSLMode`):** `SL_NONE` (default), `SL_MONEY` (`20.0`), `SL_POINTS` (`600`), `SL_ZONE` (zone edge + `InpSLZoneBufATR = 0.15 * ZoneATR`, falls back to `POINTS` if > 5 ATR or no zone). Minimum distance enforced at `max(stops_level + 2 * spread, 10 * tick)`.
- **Server Stops (`InpUseServerStops = true`):** Converts basket money TP/SL into exact price levels and modifies every ticket on the broker server; recalculated whenever a recovery trade opens.
- **Predictive Early Exit (`InpEarlyExit = true`, profit-only):**
  - Prerequisite: Net profit `>= max(InpEarlyMinProfit [0.30], InpEarlyMinProgressPct [30%] * TP)`.
  - Ordered Exit Rules:
    1. **Peak Give-Back:** Peak profit reached `>= InpPeakMinPct` (`50%`) of TP and retraced `>= InpGiveBackPct` (`35%`) from peak.
    2. **Time Stop in Profit:** Held `> InpMaxHoldBars` (`12` bars) since last entry while profitable (after `InpEarlyMinAgeSec = 20s`).
    3. **Reach Score (`< InpMinReachScore = 30`, after `20s`):** Weighted 0-100 score = Remaining distance to TP vs `InpReachATR` (`0.6 ATR`) **35%** + Profit slope over `InpPredictWindowSec` (`45s`) **30%** + Remaining bar budget (`12` bars) **20%** + Drawdown from peak **15%**.
    4. **Opposite Confirmed Signal (`InpExitOnOppSignal = true`):** Closes profitable basket immediately on confirmed opposite signal in all modes where Early Exit is enabled.

---

## 6. Filters, Account Protection & Notifications

- **Filters (Auto Entry):** HALT/PAUSE/DAYLOCK, Cooldown (`InpCooldownSec = 30s`), Loss Cooldown (`InpLossCooldownMin = 5m`), Spread (`InpMaxSpreadPts = 0`, `InpMaxSpreadPctTP = 25%`), Trading Hours (`8-22`), Friday Cutoff (`24`), Rollover (`0`), MT5 Economic Calendar News (`InpUseNews = false`, `NEWS_HIGH`, `15m/15m`, live-only).
- **Account Protection (all default `0` = OFF):** `InpMaxFloatLossPct` (close all + HALT), `InpEmergencyMarginLevel` (close all + HALT), `InpDailyLossLimit` (close all + DAYLOCK), `InpDailyProfitTarget` (stop new entries). Close-all retries every `2s` until flat; unlocked via red `RESUME` button (daily locks auto-reset at server midnight).
- **Notifications:** Sound (`.wav`), Popup, Push for Open BUY/SELL, Close (including Server TP/SL and Stop Out), Manual/Semi Signals, and Errors (60s deduplication).

---

## 7. Engineering Audit: Strengths, Risks & Upgrade Opportunities

### Strengths Worth Reusing in Custom EAs
1. **Clean 2-Stage Separation (PRE_ALERT vs CONFIRMED_BOUNCE)** with explicit confluence scoring eliminates blind limit-order catching on falling knives.
2. **SMART Recovery with Stress-Test & Margin-Level Gates** is far safer than naive geometric Martingale because it adapts to volatility and equity before opening each grid layer.
3. **Profit-Only Predictive Early Exit (Reach Score + Peak Give-Back)** captures fading scalps without prematurely realizing losses.
4. **Dynamic Server Stops Mirroring** protects basket targets during VPS/network disconnects.
5. **Operational Polish:** GlobalVariable UI persistence, Magic 0 adoption, retry loop on Guard close-all, and clear filter-block diagnostics on the panel.

### Critical Risks & Weaknesses to Fix Before Live Deployment
1. **Unsafe Factory Defaults:** `InpSLMode = SL_NONE` and all 4 Account Protection guards default to `0` (disabled). Running out-of-the-box exposes the account to total blowup on a trend day.
2. **Asymmetric Risk/Reward in Recovery:** Default `InpTPMoney = 3.0` vs `InpSLMoney = 20.0` (or `MaxStressPct = 25%`) means a single stopped-out basket can wipe out 7+ winning baskets. On XAUUSD, `InpTPAfterRecMult` should be `< 1.0` (e.g. `0.5` or break-even at Level 4+) to escape bad baskets faster.
3. **Counter-Trend Bias on Strong Breakouts:** Pure S/R bounce logic fights high-momentum trend expansions (especially during NY/News sessions on Gold). Adding an HTF trend filter (e.g., H1/H4 EMA slope or ADX regime gate) or disabling bounce entries against strong impulse breaks significantly reduces deep recovery chains.
4. **No Hard Spread Guard by Default (`InpMaxSpreadPts = 0`):** Relies solely on `25% of TP`, which can still pass during wide rollover/news spikes if TP is raised.
5. **Unverified `.mq5` Variants:** The sibling files (`SmartPullbackBounceEA1.03.mq5`, `SmartPullbackBounceScalper_v1_30.mq5`, `SmartStructuralScalper_EA.mq5`, `SSPB_Scalper_EA.mq5`) could not be inspected from Drive due to `application/octet-stream` MIME restrictions; their source logic must be audited separately once uploaded.
