---
name: mt5-ea-semi-auto-architect
description: Design, audit, optimize, and develop MetaTrader 5 (MQL5) Semi-Auto and Full-Auto Scalper EAs using multi-timeframe S/R 2-stage signal engines (PRE_ALERT and CONFIRMED_BOUNCE), basket management, FIX/SMART recovery with risk and margin caps, predictive early exit, server-side stops, and account protection. Use when the user asks to analyze, upgrade, debug, or build MT5 EAs (such as KeyDailySR, SmartPullbackBounce, SmartStructuralScalper, or SSPB), design interactive MT5 control panels, or tune scalping and recovery risk parameters in Thai or English.
---

# MT5 EA Semi-Auto Architect

Expert engineering blueprint and analysis workflow for MetaTrader 5 (MQL5) Semi-Auto and Full-Auto Scalper Expert Advisors, grounded in institutional-style daily S/R 2-stage engines, basket recovery with hard risk caps, and profit-only predictive exits.

## Reference Blueprint

See `references/key-daily-sr-ea-blueprint.md` for the full technical breakdown of the 2-stage S/R engine, 7-point bias/confluence rubric, 4 bounce confirmation patterns, FIX/SMART recovery math and stress caps, 4-factor Reach Score Early Exit, 4 SL modes, Server Stops, Account Protection, and engineering risk audit findings.

## Core Architecture Standards

1. **Multi-Timeframe Zone & Structure Engine** (D1/W1/Session anchors, ATR clustering, dynamic S/R role).
2. **2-Stage Signal Engine** (`PRE_ALERT` tick proximity + 7-point bias; `CONFIRMED_BOUNCE` closed-bar confirmation).
3. **3-Mode Operation & Interactive Control Panel** (`MANUAL` / `SEMI` / `AUTO`, GlobalVariable persistence, Hedging & Netting support).
4. **Basket & Controlled Recovery Engine** (`FIX` / `SMART` sizing with equity stress-test and Margin Level floors).
5. **Multi-Mode Basket Stops & Server-Side Safety Net** (`NONE`, `MONEY`, `POINTS`, `ZONE`, plus Server Stops mirroring).
6. **Profit-Only Predictive Early Exit** (Peak Give-Back, Time Stop in Profit, 4-factor Reach Score, Opposite Signal).
7. **Pre-Trade Filters, Account Protection & Execution Resilience** (spread/hours/news filters, 2s retry close-all guard, filling fallbacks).
