# KeyLevel Pattern Pro v1.0.3

A scanner for the whole NSE stock universe that finds classic chart patterns, Yellow / Red key-level zone reversals and
full 34 EMA band alignment, grades every signal from the measured results of signals like it, alerts you when a signal
triggers (or is breaking its trigger), and measures in **Pattern Lab** how each pattern actually did on your own saved
history.

It is a scanner only: it never places an order. It is built on Stock KeyLevel Pro's data layer (the same Upstox
requests, the same candle store, the same live-feed and REST fallbacks) and its 34 EMA band and key-level code, so the
band colours and the Yellow / Blue / Orange / Red zones match that app exactly.

## What changed in v1.0.3

- **Alerts include grade B** by default (A+, A and B all have a measured edge; C has none). A settings file saved by an
  older version that still says A is moved to B once; choose A again in Settings if you want only A.
- **A retest is no longer called a failure.** v1.0.2 warned "failed" when price went back through the level a signal
  broke and stayed there for 10 minutes. On your 2019–2026 history about half the signals that went on to reach their
  target did exactly that first (47% of daily Yellow-zone reversals, 54% of daily patterns, 45% of 4h Yellow-zone
  reversals), so most of those red warnings were false. Exiting on it also cut the average result: daily patterns
  +0.27R held to the stop or target, +0.11R exiting at the level. That state is now an amber *retesting*.
- **The ⚠ failing warning now means near the stop**: the price is 0.75R or more against the entry for 2 checks in a row
  (10 minutes). On the same history 77% of daily Yellow-zone reversals, 84% of daily patterns and 88% of 4h Yellow-zone
  reversals that got that close were then stopped. Both numbers are in Settings (*Failure warning* and *checks in a
  row*). *⚠ stopped* and *target reached* are unchanged.

## What changed in v1.0.2

- **F&O and cash apart.** The Scanner and the Alerts tab each have two tabs, *NSE F&O* and *NSE cash*, with their own
  counts (and, for alerts, their own unread badges). Every alert records its stock's tier.
- **Every alerted signal is followed.** Every 5 minutes in market hours (Settings → *Follow every alerted signal*), each
  alerted signal is checked against the live price. Its status shows in the Alerts tab's *Follow-up* column:
  - *on course* (how far toward the target, and the R so far)
  - *below entry* (still above the level it broke)
  - *retesting* (back through that level; v1.0.3: normal, not a failure)
  - **⚠ failing** (v1.0.3: 0.75R or more against the entry, near the stop, for 2 checks in a row), a warning with a
    desktop notification and a triple beep
  - **⚠ stopped**
  - *target reached*

  A *breaking now* signal whose candle closes without confirming gets a ⚠ warning too. The candle-close stage alert is
  not repeated when the follow-up already reported it.
- **A chart icon beside every symbol** in the Scanner and the Alerts tab opens that stock, timeframe and signal on the
  Chart tab. Clicking the row still works, and the table no longer redraws under a click in progress (an auto-refresh
  could swallow it).
- **No silent failures.** The Chart tab shows *Loading…* while a chart loads, and the reason with a *Retry* button if it
  cannot. Any script error shows in a red line at the top of the page, so a screenshot says what went wrong.
- Checked: ESLint (no undefined names, nothing used before it is defined), pyflakes, every element the page looks up,
  every API route the page calls, and the chart of every stock on every timeframe on your saved history (1,302 of 1,302).

## What changed in v1.0.1

**1. Grades are measured, not a checklist.** In v1.0.0 a grade added up textbook points (shape, volume, a turned band,
room to the target). On your 2019–2026 daily data those points did not pick the better signals: A+ was the worst grade
(83 signals, 37% winners, −0.13R per signal). 78 of the 83 were zone reversals, which got about 45 free points for
location and shape, and 35 were Red-zone SELLs, which lost at every grade. Now every signal is graded from the track
record of signals like it (see *Grade* below). In Pattern Lab, graded out of sample (each half of 2019–2026 from the
other half): daily A +0.13R per signal with 66% winners and 31% failed, B +0.15R with 53% winners and 40% failed,
C −0.05R; weekly A +0.31R (64% winners, 32% failed), B +0.27R (49%, 45%), C −0.13R. A and B both pay; A wins more
often and fails less, which is what separates them; C loses. The old checklist is still shown for reading the chart.

**2. Alerts only for fresh signals.** v1.0.0 alerted any signal it had not seen before. After *Import now*, a history
catch-up or a restart, signals that had triggered days earlier alerted as new, with the price already above the entry
or near the target. Now an alert fires only for a signal that triggered on the latest completed candle, and only when
less than half the way to the target is done (the *late* guard). Each alert shows the entry, the price now, stop,
target, how much of the move is done and the R:R left. A new **breaking now** alert fires when the live price crosses
an armed or forming setup's trigger during market hours, so you can act at the level instead of after the close.

**3. Yellow / Red zone reversals must still have room.** 43% of v1.0.0's daily Yellow-zone signals entered at or above
the Blue zone (69% on 4h with its own levels): the trigger was the high of the touch range, which a big candle falling
from Orange set above Blue, and the target then moved on to Orange. Now a Yellow reversal is valid only while price is
still below Blue (Red: above Orange), the target is always that zone, and a setup whose touch candle or range reaches it
is cancelled with a note. Those breakouts through Blue were not losers (+0.19R with Orange as the target), but they were
not Yellow-zone reversals; switch *Entry must still be below Blue* off in Settings to get the v1.0.0 behaviour back.

## Start

1. Extract this ZIP next to your Stock KeyLevel Pro folder, for example `E:\KeyLevel-Pattern-Pro-v1.0.2`. Coming from an
   older version: before the first start, copy the `runtime` folder from the old folder into this one. That keeps your
   imported candles, settings and alerts (press *Clear the list* on the Alerts tab to drop v1.0.0's late alerts). Or
   skip it and press *Import now* again.
2. Run `start.bat` (or `start.ps1`). It looks for a Python that is already installed (3.10 or newer: the py launcher
   newest first, then `python` on the PATH, then the usual install folders), skips any that does not start, and runs
   the app on it. **Python is never downloaded.** The only thing it may install is the `requests` package.
3. On the first start `.env` is created from `.env.example`. Put the same Upstox **Analytics token** you use in Stock
   KeyLevel Pro in `UPSTOX_ANALYTICS_TOKEN=`, then press **Reload connection** on the Settings page.
4. The dashboard opens at **http://127.0.0.1:8768** (the next free port if busy; 8765 to 8767 and 8790 to 8793 are
   skipped, so every KeyLevel app can run at the same time).
5. A banner offers to **import Stock KeyLevel Pro's saved history**. Press **Import now**: the candles that app has
   already saved are copied (its folder is only read, never changed), so the first scan needs no long download.

## Connection and data (same as Stock KeyLevel Pro)

- **Tokens**: an Analytics token (read-only, no login) or a trading access token. **Connect Upstox** (OAuth) needs
  an Upstox app whose redirect URL is exactly `http://127.0.0.1:8793/upstox/callback`. Upstox allows one redirect
  URL per app, so create a separate one for this app (Stock KeyLevel Pro keeps 8792).
- **Data plan**:

  | Stocks | Timeframes | Built from |
  |---|---|---|
  | F&O stocks (about 200) | 15m, 1h, 4h, 1D, 1W, 1M | 1-minute (15m), 30-minute (1h, 4h), daily (1D, 1W, 1M) |
  | Other cash stocks, EQ (about 2,000) | the same | 15-minute (15m), 30-minute, daily |

  Saved history: 1-minute and 15-minute candles 20 days, 30-minute 84 days, daily about 9 years. 4h candles are
  09:15–13:15 and 13:15–15:30. Only completed candles are used.
- **Requests**: one history request per series that is behind, one batched 1-minute quote per 250 stocks each minute
  during the session, one intraday request per stock after the close, under the same request budget as Stock
  KeyLevel Pro.
- **Budget share**: Upstox counts requests per account, not per app. Every minute the app checks whether Stock
  KeyLevel Pro is running (ports 8767 to 8786). While it is, this app uses **40%** of the budget (Settings → Universe,
  data and request budget), shown as *Budget 40%* in the header. Also lower Stock KeyLevel Pro's own *requests per
  30 minutes* to about 1,080, so both together stay under Upstox's 2,000.
- **Live ticks**: the chart's last price comes from the Upstox WebSocket feed; when the feed is down it falls back to
  paced REST quotes, which slow down and pause as the budget fills.
- **Cash stocks**: on by default. The first download of about 2,000 cash stocks takes one to two hours (longer while
  Stock KeyLevel Pro runs), and the scanner then holds about 1 GB of memory. Switch **Scan cash stocks too** off in
  Settings if you only trade F&O stocks.

## How a chart is read

Swings come from an ATR zigzag: a swing high counts only once price has fallen 1.5 ATR below it (1.0 ATR for
triangles and rectangles), so a pattern is never redrawn after the fact. Patterns are searched on 15m, 1h, 4h, 1D and 1W.

Every signal moves through stages:

| Stage | Meaning |
|---|---|
| Forming | The shape is complete and the trigger line is known. **Trigger** = the price a candle must close beyond (the line ± 0.25 ATR). |
| Triggered | A candle closed beyond the trigger line. Entry = that close. **Fresh** for 3 candles. |
| Retest | After the trigger, price came back to the line and held. |
| Trap | The breakout closed back inside the pattern within 3 candles. Listed (preset TR) as a setup the other way. |
| Target / stopped | The measured-move target was reached, or the stop was hit. |

### Patterns

| Pattern | Shape | Confirmed when | Target | Stop |
|---|---|---|---|---|
| Head and shoulders / inverse | Head ≥ 0.5 ATR beyond both shoulders; shoulders within 25% of the head height; the trend came from beyond the neckline | Close through the neckline by 0.25 ATR | Head-to-neckline height from the neckline | Beyond the right shoulder |
| Double / triple top and bottom | Peaks within 0.5 ATR, ≥ 10 candles apart, middle swing ≥ 2 ATR; the trend came from beyond the confirmation line | Close beyond the middle swing (triple: the extreme one) | Pattern height | Beyond the peaks |
| Rounding bottom (1D, 1W) | 30 to 120 candle base, U-shaped (curve fit ≥ 0.75, half its time in the bottom third) | Close above the rim | Base depth | Below the right side's low |
| Bull / bear flag | Pole ≥ 3 ATR within 10 candles; flag 4 to 20 candles, giving back ≤ 50% of the pole, drifting against it | Close outside the flag channel | Pole length | Beyond the flag |
| Ascending / descending triangle | Flat side touched twice within 0.3 ATR; sloping side rising (falling); starts at the first flat-side touch | Close beyond the flat side | Triangle height | Beyond the last swing of the sloping side |
| Rectangle | Two touches on each side within 0.3 ATR, ≥ 10 candles, ≥ 1.5 ATR tall; breakout in the prior trend's direction | Close beyond the range | Range height | Middle of the range |
| Cup and handle | U-shaped cup, rims within 15% of its depth; handle in the upper third, no deeper than 1/3 of the cup | Close above the rim | Cup depth | Below the handle |

Symmetrical triangles and wedges are left out: their breakout direction is close to a coin flip. When the same
breakout reads as two shapes (an inverse head and shoulders is also an ascending triangle), one signal is kept: the
more specific shape. Every number above is in Settings.

### Presets

| Preset | What it lists |
|---|---|
| P1 / P2 | Bullish / bearish reversal patterns |
| P3 / P4 | Bullish / bearish continuation patterns |
| TR | Traps: failed breakouts, as setups the other way |
| Z1 / Z1b / Z1c | Yellow-zone reversal (bullish) on 1D, on 4h, or the daily zone with a 4-hour entry |
| Z2 / Z2b / Z2c | Red-zone reversal (bearish), the mirror |
| T1 / T2 | Bullish (bearish) on every alignment timeframe: close beyond the band, middle line rising (falling) |
| X1 | A reversal pattern whose lows sit at the Yellow zone (highs at the Red zone) |

**Zone reversal (Z1)**: within 5 daily or 8 four-hour candles of a candle whose low dipped into the Yellow zone from
above, with no close below the zone since, a green candle closes above the touch range while the band's middle line
has stopped falling (or price is back above it). A wick below the zone that closed back inside is a *sweep*. Stop below
the range low; target the bottom of the Blue zone. The entry must still be below Blue: a touch candle or range that
already reaches Blue, or a break that closes at or above it, cancels the setup (the scanner notes why). Z2 is the
mirror at the Red zone, with Orange's top as the target.

**T1 / T2** list the freshest alignment first (*Aligned since*), with how far the 1D close is beyond its band and the
room to the next zone. Tick **Near band only** to skip stocks that have already run.

### Grade (measured)

Each signal is graded from the Pattern Lab results of signals like it: the same setup and side on the same timeframe,
allowed or blocked by the rules the same way. That group's average is pulled toward everything else known about the
setup (and that toward zero) by 50 signals' worth of weight, so a handful of lucky signals cannot make a top grade.
Two adjustments come on top, measured over the whole pattern family: Nifty 50's daily trend agreeing or not, and a late
entry (the breakout candle closed at least halfway to the target).

| Grade | Means | Needs |
|---|---|---|
| A+ | strongest edge | an A with expected +0.30R or more per signal, from 30 or more signals |
| A | edge, wins often | expected +0.12R or more and a win rate at least 8 points above average, from 20 or more signals |
| B | edge, wins less often | expected +0.05R or more (far targets such as bull flags: they pay, but win about a third of the time) |
| C | no edge | anything else; C can still win often with close targets and lose money on average (Red-zone SELLs) |

The app ships a track record measured on your Stock KeyLevel Pro history (217 F&O stocks; 1D and 1W from 2019, 4h and 1h
from late August 2026, 15m from late October 2026). 4h, 1h and 15m cover under a year, and on the 2026 data their own
few months did not predict the next ones, so they borrow the same setup's daily record (at most A; the grade gets a
dashed outline). To measure them on their own, run Pattern Lab on them with *Download older history* and press
**Use this run for the scanner's grades**; **Reset to the built-in record** goes back. Hover a grade for its record
(expected R, win rate, signals behind it). The v1.0.0 checklist (shape, trend, key level, band, volume, room) is still
shown on hover and in the chart panel, for reading the chart; it does not set the grade. T1 / T2 alignments are not
signals Pattern Lab can measure, so they keep a checklist grade (shown in italics).

**Move done** (scanner and alerts): how much of the way from the level (breakout line, top of a zone reversal's touch
range) to the target is already covered at the current price. Half or more is **late** (Settings → *Late*, 0 = off):
the scanner tags it and alerts skip it. On daily data, entries with half the move done made −0.05R on average.

### Rules (Settings → Rules and grades)

- **Key-level rule**: no BUY above the top of the Orange zone, no SELL below the bottom of the Blue zone.
- **Higher timeframes**: no BUY while a higher timeframe (up to 1M) is bearish, no SELL while one is bullish. Strict
  for patterns and T1 / T2; for Z1 / Z2 it only warns (a Yellow-zone bottom usually forms under a bearish daily).
- Blocked rows are hidden; tick **Show blocked** to see them greyed with the reason. The 1R room rule of Stock KeyLevel
  Pro is not used.

## Chart

Click a scanner row. The chart draws the pattern: the trigger line, its guide lines and labelled swings, and the
trigger (or entry), stop and target of the selected signal, over the 34 EMA band and the key-level zones. The panel
on the right shows every timeframe's state, band and zone, every signal on the stock, and for the selected one its
measured grade (expected R, win rate, signals behind it), how much of the move is done, the R:R left from now, and the
checklist.

## Pattern Lab

Replays the saved candles of the chosen stocks and timeframes through the scanner's own detectors, candle by candle,
and follows each signal to its stop, its target or the end of its holding window. Results are in R (entry minus stop):
+1R reached, target reached, failed, average R per signal (with and without trap exits), best and worst move, bars to
target, and the earlier and later half of the period separately. Tables by pattern, by grade, by entry timing (how much
of the move was done at the entry), by timeframe, and for the signals the rules blocked. The grade table is out of
sample: each timeframe's earlier half is graded from its later half's results and the other way round, so a grade never
sees the signal it grades (A+ needs more evidence than half the data usually gives, so it rarely appears there).
**Use this run for the scanner's grades** replaces the scanner's track record for the timeframes the run covered.
**Download every signal (CSV)** for your own analysis (it includes each signal's measured grade, expected R and move
done at the entry). Tick *Download older history* for 4h, 1h and 15m tests longer than the saved history (kept in
`runtime/lab_candles.sqlite3`; counts against the request budget).

## Alerts

- **Triggered**: a signal at or above the alert grade (Settings, default B) that triggered on the latest completed
  candle of its timeframe (15m, 1h, 4h: also no more than two candles ago in clock time), is not blocked by a rule and
  is not late. Signals that triggered earlier (after *Import now*, a history catch-up, or while the app was closed) are
  recorded without an alert; the Alerts tab counts them.
- **Breaking now** (Settings → *Alert when the live price breaks a trigger*): during market hours, the live price
  crossed the trigger of an armed or forming setup on 1h, 4h, 1D or 1W at the alert grade. It is confirmed only if the
  candle closes beyond the trigger. Once per setup per day; skipped if the price opened most of the way to the target.
- **Stages** of a signal you were alerted about: retest, trap, target, stop.

Every alert shows the entry (or trigger), the price now, stop, target, how much of the move is done and the R:R left.
F&O and cash alerts are on separate tabs. Each alerted signal is then followed every 5 minutes in market hours: the
*Follow-up* column shows on course / retesting / failing / stopped / target, and a confirmed failure (0.75R against the
entry, near the stop, for 2 checks in a row) or a stop raises a ⚠ warning (see *What changed in v1.0.3*).
Alerts show in the Alerts tab, as desktop notifications (turn them on there) and with a sound. They are kept in
`runtime/alerts.json` with the signals already alerted, so a restart does not repeat them.

## What Pattern Lab found on your saved history (v1.0.0 run, 21 Nov 2026)

Daily candles of the 217 F&O stocks Stock KeyLevel Pro had saved, signals from 1 Jan 2019 to 19 Nov 2026, default
settings, exits at the target, the stop, a trap close or the end of the holding window:

- **Best daily setups**: inverse head and shoulders +0.56R per signal (69 signals, 62% winners, positive in both halves
  of the period), bull flag +0.22R (198), ascending triangle +0.19R (54), Yellow-zone reversal +0.15R (899, 60%
  winners), triple bottom +0.10R (24).
- **Bearish setups lost on daily charts in this period**: Red-zone reversal −0.14R (1,424 signals), bear flag −0.03R,
  double top −0.05R, descending triangle −0.07R. Every SELL grade was negative, even when Nifty 50 was falling.
- **The v1.0.0 grade did not rank signals**: over all allowed signals A+ made −0.13R, A +0.01R, B 0.00R, C +0.05R.
  It ranked BUY signals only (A +0.19R, B +0.13R, C +0.07R), and SELLs scored as high while losing. v1.0.1 replaces it
  (see *What changed*).
- **The higher-timeframe rule helps**: BUY patterns it blocked made +0.11R, against +0.14R for those it allowed; for
  SELLs −0.08R against −0.02R.
- **The key-level rule did not help on daily charts**: it blocked 2,835 BUY pattern signals that made +0.16R, slightly
  better than the 707 it allowed (+0.14R). With only the higher-timeframe rule, BUY patterns made +0.16R over 3,542
  signals. Test it yourself: untick *Key-level rule* in Pattern Lab, and switch it off in Settings if your results agree.
- 4h (about 84 days saved): the signals the rules allowed made +0.21R (297), grade A +0.35R, B +0.17R. 1h and 15m have
  too little saved history to judge; use *Download older history*.

**v1.0.1 on the same data** (Yellow / Red reversals with the room rule): Yellow-zone reversals 529 signals, +0.09R,
75% winners, 23% failed (targets are the closer Blue zone); with less than half the move done at the entry +0.13R.
Red-zone reversals −0.09R (873). Out-of-sample grades (Pattern Lab): daily A +0.13R (31% failed), B +0.15R (40%
failed), C −0.05R; weekly A +0.31R, B +0.27R, C −0.13R.

These are averages over many signals, before brokerage and slippage, measured on stock prices (not options).
Past results do not guarantee future ones; every signal still needs a stop.

## Files

| Folder | What |
|---|---|
| `core/` | swings, patterns, zone reversals, analyzer, checklist (`grade.py`), measured grades (`edge.py`, `track_record.json`), entry timing (`late.py`), presets; band, key levels, timeframes, universe (Stock KeyLevel Pro's) |
| `lab/` | Pattern Lab |
| `app/` | market data and scanner, service, server, alerts, OAuth |
| `brokers/` | Upstox REST gateway and live feed (Stock KeyLevel Pro's) |
| `data/` | candle store (Stock KeyLevel Pro's format) |
| `ui/` | dashboard, chart |
| `tests/` | 76 tests: detectors on drawn shapes and near-misses, no look-ahead, zone reversals and their room rule, measured grades, alert timing, the whole app on a fake Upstox gateway |
| `runtime/` | your settings, candles, alerts, and a Pattern Lab track record if you chose one (kept when you update: extract a new version over this folder) |

## Built and tested

All 76 tests pass on Python 3.10 and 3.13. Every screen was checked in a browser on a fake Upstox gateway, and the
scanner and Pattern Lab were run on a copy of Stock KeyLevel Pro's saved candles. Not tested: a live Upstox
connection (only your PC can reach it) and `start.bat` on Windows. If anything stops, send a screenshot.
