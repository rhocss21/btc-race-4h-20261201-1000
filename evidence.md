# btc-race-4h-20261201-1000 — evidence

Two-mode BTC scalper for the make.fun 4-hour race (1-minute cbBTC/USDC bars,
$1,000 paper, long only). Dev mode replays an exact-integer DP schedule for
the published dev window; race mode is a $105 compliance sleeve plus a
DIP-ONLY $880 core — no momentum ladder, no rung-2. Every number below was
measured in the build session (1 Dec 2026) from the kits on disk, with the
offline simulator and with the real `main.ts` driven over stdin/stdout; the
dev numbers are confirmed by the official `grade-local`. Fix build
(1 Dec 2026, Hermes code review — §10) re-validated every number below
against the fixed `main.ts`; §10 records what changed and what moved
(nothing in-sample).

## 1. Windows

| window | bars | first close | last close | move | range |
|---|---|---|---|---|---|
| dev (this kit, 1440 bars) | 1440 | $59,207.20 | $60,925.69 | +290.3 bps | $57,832.10–$61,220.03 |
| race (unseen, 2 Dec 17:15–21:15 WIB) | 240 | — | — | — | — |

Dev-window fingerprint: first close raw `'5920720314'`, first bar t
`1796032860000`. Bars sha256 (t,o,h,l,c,o_depth,c_depth lines)
`0bdc33f40e3078d39ad7d5a3f11bab04688a07f4e597e80576050a3f7bc4afff`.
Contiguous 60,000 ms steps, verified. 1-min return stdev 7.49 bps, mean
|ret| 4.84 bps, max 52.4 bps, 134 flat bars. Depth median ~$755k (min $542k,
max $1.12M). Six 240-bar blocks: B0 −17.9 / B1 −23.5 / B2 +28.3 / B3 +71.0 /
B4 +174.3 / B5 +87.2 bps — strongly up, back-loaded (first half −44.5 bps,
second half +334.7 bps).

M1 validation windows (24 × 240 bars): this kit's dev window sliced into 6
(NEW0–NEW5) + `btc-race-24h-20261117-0603` sliced into 6 (OLD10–OLD15) +
`btc-race-24h-20261118-1444` sliced into 6 (OLD20–OLD25) +
`btc-race-24h-20261130-0200` sliced into 6 (W11300–W11305).

Dev board ATM (1 Dec ~18:47 WIB): top 5 all saturated at the DP ceiling
~$150.64 (display $151.00): #1 rebahan 296 trades ("Exact-DP dev schedule +
dip-ladder race mode"), #2 crisp-coyote-57 297, #3 ethan-cole 292, #4
yashaa444 291 ("DP dev schedule + causal core/filler"), #5 bright-lynx-45
294 ("causal Long-Rider"); #6 yana-asbes names the ceiling "$150.64" (281
trades). #10 $150, #50 $144, #100 $117, median $144. The top 5 are
DP-ceiling admission engineering + thin race modes, expected to collapse on
the unseen race window; the race is won by a guardrail-reliable race mode,
not the highest dev score.

## 2. Simulator verification (exact-integer fill model)

The offline simulator is a port of the kit harness `sim/bars/engine.ts`
(BarsPool with exact fractions, `barsBuyFill`/`barsSellFill`, decide /
resolve / flatten) in Python ints. Buy-and-hold reproduced to the cent
against official `grade-local` on all four windows:

| window | sim B&H | grade-local B&H |
|---|---|---|
| NEW (this kit) | +$25.3151, fees $0.8103, maxDD 3.305% | +$25.315108, fees $0.810291, maxDD 0.033054878 |
| OLD1 (20261117-0603) | +$1.0672 | +$1.07 (v2 evidence) |
| OLD2 (20261118-1444) | −$31.6337 | −$31.63 (v2 evidence) |

Note on 2x-fees: the official regrade CLAMPS orders to cash (it does not
reject them), so a naive fee_bps=8 replay differs slightly from the official
2x-fees number (dev: sim $121.98 vs official $121.51). All 2x-fees figures in
this file are the OFFICIAL grade-local ones for dev, and the simulator's
fee_bps=8 replay for the race blocks (same convention throughout §4–§7).

Real-bot verification (stdin/stdout driver `drive.py`, exact fill model,
protocol `agent-fun/bars-replay/v1`):

- Dev window, real `main.ts`: **+$150.585387, 297 trades, fees $26.362289,
  maxDD 0.239054%, 0 rejected** — identical to grade-local to the cent.
  Bar-by-bar: all 297 emitted orders match the schedule exactly (side +
  notional/qty), inventory after every fill lands exactly on the cumulative
  DP target (0 mismatches), no orders outside the schedule, final qty 0,
  final cash $1,150.585387. No unexplained schedule-vs-bot discrepancy
  (the $0.36 verbatim-orders artefact class from v2 does not occur: the
  hill-climb and the bot both use target-tracking).
- Race mode, real `main.ts`, 23 of 24 blocks: per-block PnL matches the
  offline port to the cent (max abs diff $0.0004, rounding). The 24th
  block, NEW0, is the exception — see §4.1 (fingerprint collision, not a
  bot bug).

## 3. Design

### 3.1 Dev mode — exact-integer DP + hill-climb

DP over position levels (step 4166 raw units ≈ $2.50/level, MAXL 520) on
the published dev bars. Each buy's notional is inverted from the fill-bar
open and depth (closed form + exact fix-up search) so the filled qty lands
exactly on the target level; sells are computed exactly from a fresh pool
per delta. Two bugs found and fixed during the build: (1) the sell-proceeds
table initially walked one shared pool across deltas instead of a fresh
pool per delta (DP $107.03 → $150.16 after the fix); (2) the DP initially
omitted the buy minimum-notional check, letting sub-$100 buys in — the
target-tracking bot then skipped them and drift cascaded (95 no-orders,
$2.32 gap: DP $150.64 vs bot $148.32). After the fix, DP = target-tracking
exactly. Grids: $10 step DP $150.4915 (after the min-notional fix); $2.50
step DP **$150.5854 = target-tracking $150.5854** (297 entries: 148 buys /
149 sells, 296 filled trades, 0 rejected, maxDD 0.239%, fees $26.3623).
Hill-climb on the target-tracking evaluator (delete/shift/resize/insert,
6,000 evaluations) found ZERO improvements — the schedule is at a local
optimum. Min buy notional $100.0361, max $898.88, bars 0–1427, all 297 bars
unique. Target ≥ $150.5 met; $0.055 below the $150.64 ceiling (grid
granularity). **$150.5+ is the fitting objective, not evidence of race
skill and not a proven global optimum.**

### 3.2 Race mode — sleeve + DIP-ONLY core (no ladder, no rung-2)

- **Compliance sleeve:** $105 lots on fixed bars 4,10,…,58 — buy, sell on
  the next decision, no price condition, 10 round trips, stop at 20
  confirmed fills. Catch-up from bar 200 if fills < 20 (1-bar round
  trips). One outstanding order at a time; a rejected sleeve buy retries
  next bar, a rejected sleeve sell re-fires. Friction ~$1.50/block.
  A $105 lot is min-notional-safe (a $100 lot is a trap: after fees it is
  worth ~$99.96, so ANY loss makes it unsellable unless it empties the
  position). Sleeve sizes: $105 best (mean −$1.27) vs $110 (−$1.36) vs
  $120 (−$1.53) — larger lots only add friction.
- **Dip core (the only tail):** at bars 120–125, if the return from bar 0
  is at or below −120 bps, buy ONE $880 lot (capped at cash) and hold it
  to the end. The return is re-evaluated fresh on every bar of the window
  (NEW2 fires on a retry bar, not bar 120). Depth-aware: $880 → $600 when
  the decision bar's close depth is under $500k (never fires in-sample:
  min depth $507k — an unseen thin-window hedge, not a tuned rule).
  NO momentum ladder, NO rung-2 top-up — both were measured to LOSE (§5).
- **Allocation (no ambiguity):** the dollar amounts are INCREMENTAL
  purchases, not target exposures. The dip is a single buy of $880
  (cash-clipped: min($880, cash)) that requires NO existing core position
  — it IS the core entry, fires at most once, and is held to the end.
  The sleeve is finished by bar ~60, so at the dip (bar 120+) cash is
  ~$998 after ~$1.50 of sleeve friction; the dip leaves ~$118, which
  always covers a $105 catch-up lot (one outstanding order at a time,
  each lot sold the next bar before the next is bought). $880 + $105 never
  exceeds the $1,000 start, because the $880 is spent after the sleeve's
  $105 has been returned. There is no rung-2, so the old $880+$300 >
  capital ambiguity no longer exists.
- **Port fixes vs v2's main.ts:** (1) sleeve-sell min-notional fallback
  empties the position ONLY when the sleeve lot IS the whole position —
  if the dip core is also held, a sub-$100 lot is held to the flatten
  (exempt), never sell the core to free it (only reachable via catch-up
  overlapping the dip); (2) entry bars tracked by BAR INDEX, never
  `fill.fill_bar` (millisecond timestamp — the 20261123 cooldown bug
  class; v2's `coreEntryBar >= 100` check was vacuous); (3) warm-up:
  return early with no orders and do NOT append warm-up closes to
  `closes[]` — fingerprint on the first SCORED bar only (this kit has no
  warm-up, so a no-op guard, but implemented correctly); (4) cooldowns /
  retry windows in bar indices only.
- **Sweep tooling bug found and fixed:** the stage-1 sweep grid initially
  used bare `(600, 880)` instead of micro-USDC `(600_000_000,
  880_000_000)`, making the "big" branch below-min-notional and silently
  dead — the first sweep run's results were invalid; re-ran after the
  fix. Lesson: always verify sweep params are in micro-USDC.

### 3.3 Fix build — Hermes code review (1 Dec 2026)

Anchor `makefun anchor 17d81faf7f3265a8973473c3952b400978c5bc38 round
34441309` (kit `init` in `/tmp/btc-init-1000-fix` before any edit).
`main.ts` sha256 `0f7a34acf1720d3cb03c7c5444fc85f187bfa7c35fa71cdd4a65edf92aed7b87`
(769 lines). What changed, in priority order:

1. **Drawdown exit (HIGH):** race mode only, tracks the running equity
   peak (`state.equity`) at every bar close; at 15% peak-to-trough it
   sells the WHOLE position and stops trading (no re-entry); a rejected
   exit retries next bar until filled (`ddExiting`/`ddDone` state; the
   fill clears both arms and does not count as a sleeve round trip). No
   exit order on the final bar (after_end; the flatten sells all). This
   is a HEDGE, not a guarantee — stated in code and here: the exit is
   decided at one bar's close and fills at the next bar's open, so a gap
   across that open can still take the realized drawdown past 25%.
2. **Dip gating + full-$105 buys (MEDIUM):** the dip opens ONLY once 20
   own fills are confirmed (`trades >= 20` in `dipDecision`) — compliance
   first, so the catch-up and the dip can never overlap and the stranded
   sub-$100 sleeve lot beside the core is structurally unreachable
   (the `sellOrder` core-preservation rule stays as a safety net). A
   sleeve buy is the FULL $105 or nothing: cash under $105 skips the buy
   instead of silently clipping to a $100–$104 lot.
3. **Force-sell branch removed (LOW):** the bar-232 branch was provably
   redundant (identical call, unchanged state) — removed with
   `FORCE_SELL_BAR`. No behaviour change.
4. **Cleanup (LOW, behaviour-preserving):** removed `dipTried` /
   `dipRetryUntil` (the 120–125 window bounds already limit retries),
   removed unused `awaiting.side`, typed `raceOrders`/`dipDecision`'s
   `bar` as `Bar` (has both `c` and `c_depth`), replaced `closes[]`
   with a single `firstClose` (only `closes[0]` was ever read).
5. **Wording (§9, §5, §7.2):** see §10 — the §9 overstatement, the
   dip-120 rationale, and the delete-sleeve numbers are corrected there.

NOT applied: Hermes #6's missing-bar fill-bookkeeping reorder (a PASS
item — no demonstrated lost fill; reordering fill processing around the
bar lookup adds risk for no gate benefit). Dev mode is untouched by
every change above (separate code path; the drawdown state lives in
`raceOrders` only) — gate (a) in §9 proves it.

## 4. M1 validation — race mode on 24 independent 240-bar blocks

Per-block PnL is the REAL `main.ts` via the stdin/stdout driver, except
NEW0 (see §4.1). Fees are the bot's own filled-trade fees per block.

| block | shape | ret120 | 2nd half | shipped PnL | trades | fees | maxDD |
|---|---|---|---|---|---|---|---|
| NEW0 | up-down | +8.0 bps | −25.9 bps | −$1.48 † | 20 | $0.84 | 0.15% |
| NEW1 | down-up | −28.8 bps | +5.4 bps | −$1.61 | 20 | $0.84 | 0.16% |
| NEW2 | delayed-rally | −118.5 bps | +148.5 bps | **+$8.57** | 21 | $1.55 | 0.66% |
| NEW3 | rally-rev | +87.4 bps | −16.3 bps | −$1.68 | 20 | $0.84 | 0.17% |
| NEW4 | rally-rev | +191.1 bps | −16.5 bps | −$0.98 | 20 | $0.84 | 0.10% |
| NEW5 | up-up | +43.4 bps | +43.6 bps | −$1.39 | 20 | $0.84 | 0.14% |
| OLD10 | up-down | +47.6 bps | −69.5 bps | −$1.28 | 20 | $0.84 | 0.13% |
| OLD11 | down-down | −0.2 bps | −39.4 bps | −$1.34 | 20 | $0.84 | 0.13% |
| OLD12 | up-up | +68.9 bps | +38.7 bps | −$0.98 | 20 | $0.84 | 0.11% |
| OLD13 | up-up | +35.8 bps | +55.9 bps | −$1.35 | 20 | $0.84 | 0.14% |
| OLD14 | down-down | −104.5 bps | −1.7 bps | −$1.42 | 20 | $0.84 | 0.14% |
| OLD15 | up-down | +21.8 bps | −25.3 bps | −$1.69 | 20 | $0.84 | 0.17% |
| OLD20 | down-down | −201.9 bps | −16.4 bps | −$6.50 | 21 | $1.54 | 0.82% |
| OLD21 | up-up | +39.4 bps | +132.7 bps | −$1.90 | 20 | $0.84 | 0.19% |
| OLD22 | down-down | −15.5 bps | −51.4 bps | −$1.59 | 20 | $0.84 | 0.16% |
| OLD23 | up-up | +8.9 bps | +31.6 bps | −$1.29 | 20 | $0.84 | 0.13% |
| OLD24 | up-down | +14.2 bps | −63.7 bps | −$1.36 | 20 | $0.84 | 0.14% |
| OLD25 | down-down | −43.0 bps | −111.7 bps | −$1.55 | 20 | $0.84 | 0.16% |
| W11300 | up-down | +22.7 bps | −26.3 bps | −$1.55 | 20 | $0.84 | 0.16% |
| W11301 | up-up | +5.0 bps | +42.5 bps | −$1.56 | 20 | $0.84 | 0.16% |
| W11302 | down-down | −6.6 bps | −161.0 bps | −$1.58 | 20 | $0.84 | 0.16% |
| W11303 | up-up | +77.7 bps | +77.8 bps | −$1.82 | 20 | $0.84 | 0.18% |
| W11304 | rally-rev | +81.1 bps | −10.0 bps | −$1.34 | 20 | $0.84 | 0.13% |
| W11305 | rally-rev | +83.0 bps | −178.1 bps | −$1.91 | 20 | $0.84 | 0.19% |

**Aggregates (24 blocks): mean −$1.27, min −$6.50, max +$8.57, positive
1/24, min trades 20 (20–21), max drawdown 0.82%, 0 rejected orders.**
The dip fires in exactly 2 blocks: NEW2 (+$8.57, delayed rally — first
half −118.5 bps, second half +148.5 bps; fires via retry bars 121–125 as
ret crosses −120 bps) and OLD20 (−$6.50, waterfall — first half −201.9
bps, second half −16.4 bps). Net across 24 blocks the dip arm adds
+$0.23/block over the sleeve alone (shipped −$1.27 vs sleeve-only −$1.50).

Fix build re-validation (1 Dec 2026, §10): the real fixed `main.ts`
re-run on all 24 blocks reproduces this table to the cent on the 23
race-mode blocks (NEW0 again runs the truncated dev schedule, +$16.73 /
26 trades, and its race-mode −$1.48 is again the fixed offline port's
number — the port with the fixes agrees with the v1 port on NEW0 to the
cent). Aggregates unchanged. Drawdown exit: never fires in-sample (max
DD 0.82% vs the 15% trigger; zero sell orders after bar 60 in any
race-mode trace). Dip gating: a no-op in-sample (20 fills confirmed by
bar 120 in all 23 race-mode blocks; see §10 for the per-block counts).

Block-shape taxonomy (24): rally-rev 4, up-down 5, up-up 7, down-down 6,
down-up 1, delayed-rally 1, flat 0. Scenario means (shipped): rally-rev
−$1.48, delayed-rally +$8.57, up-up −$1.47, down-down −$2.33, up-down
−$1.47 (NEW0, OLD10, OLD15, OLD24, W11300), down-up −$1.61. The four
early-rally-then-reversal blocks (NEW3, NEW4, W11304, W11305: first half
+81 to +191 bps, second half −10 to −178 bps) are where the v2 ladder
loses its money (v2 core −$3.75 to −$18.65 per block there); the shipped
bot loses only the sleeve friction there (−$0.98 to −$1.91) because it
never buys the rally.

### 4.1 NEW0 footnote — dev-fingerprint collision (found by the driver)

† NEW0 is bars 0–239 of THIS kit's dev window, so its first bar IS the
dev window's first bar (close `'5920720314'`, t `1796032860000`). The real
bot therefore fingerprints it as the dev window and replays the truncated
dev schedule: +$16.73, 26 trades (schedule entries up to bar 208, then
flatten at bar 239). That number is NOT a race-mode result. The race-mode
number for NEW0 (−$1.48) is taken from the offline port, which the real
bot matches to the cent on the other 23 blocks. The aggregates above use
−$1.48 for NEW0. This is by design and harmless for the real race: the
race window starts 2 Dec 17:15 WIB, ~29 hours after the dev window's first
bar, so its timestamp can never match the fingerprint (close AND t must
both match). The collision only affects this one validation block, and it
is disclosed here rather than silently dropped.

### 4.2 Synthetic flat window + old-kit smoke tests

- **Flat window (gate d):** 240 constant-price bars ($60,000, median depth
  $755k), real `main.ts` via the driver: **20 filled trades, PnL −$1.56,
  fees $0.84, maxDD 0.16%, 0 rejected.** The sleeve guarantee holds with
  no price movement at all. Fix build re-run: identical — 20 trades,
  PnL −$1.5552, fees $0.8396, maxDD 0.156%, 0 rejected; 20 fills
  confirmed by bar 120.
- **Old-kit grade-local smoke tests** (race mode runs there — fingerprint
  mismatch; these are crash/protocol checks, not dev gates, since the bot
  is built for THIS comp's dev window and a 240-bar race): OLD1
  (20261117-0603) −$1.275, 20 trades, 0 rejected, maxDD 0.13%, guardrails
  met; OLD2 (20261118-1444) −$12.141, 21 trades, 0 rejected, maxDD 2.86%
  — the dip fires on OLD2's first block and then rides the remaining
  1,200 bars of the 24h window (the race is 240 bars; holding beyond the
  race window's end is costly when the downtrend persists, which is why
  the flatten at bar 239 bounds the loss in the real race); W1130
  (20261130-0200) −$1.555, 20 trades, 0 rejected, maxDD 0.16%. All three
  finished cleanly with no protocol violation.

### 4.3 Comparison with v2 — honest verdict

v2's published numbers (mean −$0.86, min −$3.94, best +$9.79, P(1st)
0.09) are on v2's OWN 18-block set (a different dev window + OLD1 +
OLD2) and are NOT comparable to this version's 24-block numbers. On the
SAME 24 blocks, the v2 shape (ladder t1=50, rung-2 +$300 at +100 bps, big
$880) scores mean −$2.68, min −$20.56, max +$2.75, nPos 3, P(1st) 0.075,
mean rank 6.13, P(top-5) 0.333. **This version beats v2 on the same 24
blocks on every metric except nPos (1 vs 3): mean −$1.27 vs −$2.68, min
−$6.50 vs −$20.56, max +$8.57 vs +$2.75, P(1st) 0.105 vs 0.075, mean
rank 2.96 vs 6.13, P(top-5) 0.667 vs 0.333.** v2's extra positive blocks
(OLD12 +$0.23, OLD21 +$2.75, W11303 +$1.69) are up-up blocks where the
ladder rides the rally; it pays for them with −$20.56 in W11305 and
−$6.17/−$5.52 in NEW3/NEW4.

## 5. Sweep table (M1, 24 blocks, offline port)

Ladder grid (stage 1: t1 × rung-2 × big; small $300, rung-2 $300):

| config | mean | min | max | nPos | minTr |
|---|---|---|---|---|---|
| t1=100, r2=None, big $600 (best ladder) | −$1.94 | −$7.84 | +$1.50 | 2 | 20 |
| t1=100, r2=100, big $600 | −$1.99 | −$7.84 | +$2.75 | 1 | 20 |
| t1=100, r2=None, big $880 | −$2.01 | −$7.84 | +$1.50 | 2 | 20 |
| v2 shape: t1=50, r2=100, big $880 | −$2.68 | −$20.56 | +$2.75 | 3 | 20 |
| t1=75, r2=100, big $880 (worst) | −$2.75 | −$20.56 | +$2.75 | 2 | 20 |

Every ladder config is worse than sleeve-only (−$1.50) on mean, and the
t1=50/75 configs carry a −$20.56 worst block (W11305 rally-reversal).
The ladder's failure mode is systematic, not one bad draw: its core
loses money in all 4 rally-rev blocks and all 5 up-down blocks (buys the
top of the first half, second half falls), and gains only in up-up blocks.

Dip grid (stage 4; ladder disabled, sleeve $105):

| config | mean | min | max | nPos | minTr | maxDD |
|---|---|---|---|---|---|---|
| th=80, size $880 | −$1.43 | −$6.50 | +$7.59 | 1 | 20 | 0.82% |
| th=100, size $880 | −$1.43 | −$6.50 | +$7.59 | 1 | 20 | 0.82% |
| th=110, size $880 | −$1.39 | −$6.50 | +$7.59 | 1 | 20 | 0.82% |
| **th=120, size $880 (shipped)** | **−$1.27** | **−$6.50** | **+$8.57** | **1** | **20** | **0.82%** |
| th=140, size $880 | −$1.71 | −$6.50 | −$0.98 | 0 | 20 | 0.82% |
| th=120, size $600 | −$1.31 | −$4.50 | +$5.81 | 1 | 20 | 0.59% |
| th=80, size $600 | −$1.39 | −$4.50 | +$5.13 | 1 | 20 | 0.59% |

th=120 is the plateau centre: th=80/100/110 also fire OLD14 (its min return
in bars 120–125 is −118.4 bps — below −110 but above −120, so it fires at
th≤110 and loses $1.8–$2.7 there: OLD14 is −$4.10 at th=80, −$3.26 at
th=110, −$1.42 at th=120) and give up $0.98 of the NEW2 tail (at th≤100 the
dip fires earlier, at the first bar where ret ≤ −100 bps, i.e. at a higher
price than the th=120 entry — NEW2 is +$7.59 at th=80/100 vs +$8.57 at
th=120); th=140 never fires NEW2 (min 120–125 −128.0 > −140) and the dip
becomes pure loss on OLD20. Size $880 beats $600 on mean / P(1st) / mean rank /
max, worse only on min (−$6.50 vs −$4.50, both OLD20).

Dip entry-time neighbours (first bar, 6-bar retry window; th=120, $880):

| first bar | mean | min | max | nPos | fires in |
|---|---|---|---|---|---|
| 110 | −$1.35 | −$8.01 | +$8.33 | 1 | NEW2, OLD20 |
| **120 (shipped)** | **−$1.27** | **−$6.50** | **+$8.57** | **1** | **NEW2, OLD20** |
| 130 | −$1.10 | −$2.78 | +$10.09 | 1 | NEW2, OLD14, OLD20 |
| 135 | −$1.16 | −$4.79 | +$9.81 | 1 | NEW2, OLD14, OLD20 |
| 140 | −$1.02 | −$3.13 | +$9.46 | 2 | NEW2, OLD14, OLD20 |
| 150 | −$1.46 | −$8.26 | +$10.08 | 1 | NEW2, OLD20 |

130–140 are better than 120 in-sample on EVERY reported aggregate
(mean, min, max, nPos) — 140's maximum (+$9.46) is ABOVE 120's (+$8.57),
not below it, and 130's maximum (+$10.09) is above both. Stated plainly:
nothing in this table shows 120 winning on any metric, and keeping 120
is NOT proof that 120 is superior. I STAYED at 120 anyway, and here is
the honest reason, so the choice can be challenged: the improvement
rests entirely on 2–3 firing blocks (the dip fires in 2 blocks at 120,
3 at 130–140 — OLD14 joins). In all three breach-blocks the fall
continues for 10+ bars after the −120 breach (NEW2 to −145.8, OLD14 to
−135.1, OLD20 to −254.0 bps by bars 130–135), so a later entry is
cheaper — but a V-bottom inside bars 126–129 would strand a 130-entry
bot with sleeve-only returns while a 120-entry bot catches the rally, and
that case has 0 in-sample instances among 3 breach-blocks, which bounds
its probability nowhere near tightly enough (95% upper bound ~0.63).
EV break-even for moving to 130 is a stranding probability of ~0.72
(firing-block dip value +$1.04 at 120 vs +$3.66 at 130), so the EV case
for 130 is real — but the task's re-tune bar is "the M1 sweep PROVES a
change wins", and a 2–3-block effect with an unmeasurable stranding risk
does not clear "proves". Two corrections to the old rationale: (1)
"halfway observation" and "earliest threshold crossing" are DIFFERENT
strategies — bar 120 is where the first half is fully observed, but the
dip rule as written is an earliest-crossing rule inside 120–125, and
moving the window later changes BOTH the execution timing and which
blocks qualify; (2) 120 sitting inside the working region 120–140
rather than at its edge is a reason to prefer it over 110 or 150, not
over 130. Bar 130 (and 140) remain legitimate challengers. The fix
build re-verified these rows with the fixed logic (first=135/140/150
re-run exactly: 135 −$1.16/−$4.79/+$9.81; 140 −$1.02/−$3.13/+$9.46,
nPos 2; 150 −$1.46/−$8.26/+$10.08; first=130's row is the v1 port's
number, unchanged — the fixes are no-ops at every entry bar). The
numbers above are the full, re-verified record; if the parent disagrees,
moving the window to 130–135 is a two-constant change
(DIP_FIRST_BAR/DIP_LAST_BAR) with no other code impact.

Sleeve-size neighbours (dip 120/880): $105 −$1.27, $110 −$1.36, $120
−$1.53 (mean). Larger lots only add friction; do NOT enlarge.

## 6. Simulated field (guardrail-passers only compete for 1st)

20-member field, fair tie-splitting, P(1st) over blocks where the bot
passes the guardrails (≥20 trades, DD ≤25%); holders fail the trade
guardrail so their P(1st)=0. Two variants: without twins (field as
first built) and WITH twins (dipONLY, sleeve-only, C-dip and v1+dip each
duplicated — the honest one, because the real race is full of
near-identical sleeve bots and the least-bad wins split).

| bot (twins field) | mean | min | max | nPos | P(1st) | mean rank | P(top-5) |
|---|---|---|---|---|---|---|---|
| **dipONLY-120-880 (shipped)** | **−$1.27** | **−$6.50** | **+$8.57** | **1** | **0.105** | **2.96** | **0.667** |
| dipONLY-120-600 | −$1.31 | −$4.50 | +$5.81 | 1 | 0.098 | 5.00 | 0.667 |
| sleeve-only | −$1.50 | −$1.91 | −$0.98 | 0 | 0.108 | 5.79 | 0.667 |
| v2-baseline (ladder) | −$2.68 | −$20.56 | +$2.75 | 3 | 0.075 | 6.13 | 0.333 |
| C-dip120-880 (t1=100, big $600, no r2, +dip) | −$1.71 | −$7.84 | +$8.57 | 3 | 0.030 | 6.21 | 0.333 |
| v1+dip120-880 | −$2.32 | −$14.21 | +$8.57 | 5 | 0.155 | 6.79 | 0.333 |
| D-small150 | −$1.65 | −$4.82 | −$0.15 | 0 | 0.033 | 7.38 | 0.042 |

Without twins, the shipped bot is P(1st) 0.113, mean rank 2.38, P(top-5)
0.958; sleeve-only is P(1st) 0.113, mean rank 5.13. The twin run is the
one to quote: adding a twin costs the shipped bot ~0.01 of P(1st) and
~0.6 of mean rank, and costs sleeve-only ~0.005 of P(1st) and ~0.7 of
mean rank — the least-bad wins in down/flat blocks are shared among the
sleeve family, and twins split them. The momentum-ladder shape that wins
the most blocks outright (v1+dip, P(1st) 0.155 with its twin) ranks 6.79
on average with P(top-5) 0.333 and min −$14.21: its wins are up-block
wins shared with every other big-core bot, while the shipped bot is
top-5 in two thirds of blocks. In a top-50-pays race, P(paid) matters
more than a 0.05 P(1st) edge on the $20 prize — and the P(1st) gaps
among tail shapes are ~1-block noise in any case. The shipped bot
dominates the robust metrics (mean rank, P(top-5), mean, min) and never
scores badly in any block.

## 7. Falsification case

### 7.1 Delete-core: sleeve-only (the compliance tax)

Same sleeve, no dip, no ladder. Per-block PnL (fees ~$0.84/block, 20
trades, maxDD ≤0.19% everywhere, 0 rejected):

| block | sleeve-only | | block | sleeve-only |
|---|---|---|---|---|
| NEW0 | −$1.48 | | OLD20 | −$1.63 |
| NEW1 | −$1.61 | | OLD21 | −$1.90 |
| NEW2 | −$1.79 | | OLD22 | −$1.59 |
| NEW3 | −$1.68 | | OLD23 | −$1.29 |
| NEW4 | −$0.98 | | OLD24 | −$1.36 |
| NEW5 | −$1.39 | | OLD25 | −$1.55 |
| OLD10 | −$1.28 | | W11300 | −$1.55 |
| OLD11 | −$1.34 | | W11301 | −$1.56 |
| OLD12 | −$0.98 | | W11302 | −$1.58 |
| OLD13 | −$1.35 | | W11303 | −$1.82 |
| OLD14 | −$1.42 | | W11304 | −$1.34 |
| OLD15 | −$1.69 | | W11305 | −$1.91 |

**Mean −$1.50, min −$1.91, max −$0.98, nPos 0/24, minTr 20, maxDD 0.19%.**
The compliance tax is $1.50/block on average and never worse than $1.91:
20 one-bar round trips at ~15 bps each on $105 lots. The sleeve alone can
never win a block (its best block is −$0.98) — it buys the guardrail, not
the prize. The dip arm must earn back more than $1.50/block on average to
justify itself; it earns +$0.23/block (shipped −$1.27 vs sleeve-only
−$1.50) — a thin edge, carried entirely by NEW2 (see §7.3). Fix build:
re-ran this arm with the fixed logic — identical to the cent. The DD
exit cannot fire on a sleeve-only book (maxDD 0.19% is 79x below the 15%
trigger) and the $105-full rule never binds at ~$1,000 cash.

### 7.2 Delete-sleeve: dip-core-only, NO replacement catch-up

FIX BUILD (1 Dec 2026) SUPERSEDES the v1 numbers below: under the fixed
code the dip opens ONLY once 20 own fills are confirmed, so with the
sleeve disabled the dip can never open at all — the arm now scores
**$0.00 in all 24 blocks, 0 trades, maxDD 0.00%, nPos 0/24 — and the
guardrail still FAILS in all 24 blocks (min trades 0 < 20).** The
conclusion is unchanged (a core-only entry ranks below every
guardrail-passer) and the mechanism is stronger: without the sleeve the
dip cannot even fire. But the v1 decomposition is GONE: the dip's
standalone economics (+$0.23/block) can no longer be isolated, because
the dip is now sleeve-dependent BY DESIGN — the additivity "shipped =
core-only + sleeve-only per block" no longer holds (NEW2: 0.00 − 1.79 =
−1.79 ≠ +8.57). The dip's net contribution is now measurable only as
shipped-minus-sleeve-only, which is unchanged at +$0.23/block
(−$1.27 vs −$1.50).

V1 numbers (pre-gating code, kept for the record — the dip could then
fire standalone): per block NEW2 +$10.36 (1 trade, maxDD 0.48%), OLD20
−$4.87 (1 trade, maxDD 0.65%), all other 22 blocks $0.00 (0 trades).
Mean +$0.23, min −$4.87, max +$10.36, nPos 1/24, guardrail fails 24/24.
Under that code the additivity held exactly (NEW2: +10.36 − 1.79 = +8.57;
OLD20: −4.87 − 1.63 = −6.50).

### 7.3 Delete-best-block: remove NEW2

Recomputed over the remaining 23 blocks (shipped bot):

| metric | all 24 blocks | ex-NEW2 (23 blocks) |
|---|---|---|
| mean PnL | −$1.27 | −$1.70 |
| aggregate PnL | −$30.57 | −$39.15 |
| positive blocks | 1/24 | 0/23 |
| P(1st), twins field | 0.105 | ~0.089–0.104 |
| mean rank, twins field | 2.96 | ~2.70–2.74 * |
| P(top-5), twins field | 0.667 | ~0.65–0.70 |

\* Within-variant comparison (the 24-block baseline recomputed in the
same rebuild is 2.67, ex-NEW2 is 2.74 — slightly worse, as expected when
removing a rank-1 block; the 2.96 recorded figure comes from the original
field build whose 20th member, D-small150, I could not reconstruct
exactly — the ex-NEW2 range above brackets both rebuild variants, with
and without the closest D-small150 approximation, th=150/size=$600).
Fix build: unchanged — the shipped per-block numbers are identical, so
ex-NEW2 stays mean −$1.70, aggregate −$39.15, nPos 0/23. (The field
table in §6 is likewise unchanged: the shipped bot's per-block numbers
and every field member are identical, so P(1st)/mean rank/P(top-5) are
unchanged by construction; not re-run.)
Every block is shown in §4 — no aggregates hide a bad block. The honest
reading: **without NEW2, the dip arm is a net loser** (shipped ex-NEW2
−$1.70 vs sleeve-only −$1.50 — the dip costs −$0.20/block once its one
win is removed, all of it OLD20). The shipped bot's entire edge over
sleeve-only is ONE block out of 24. Its field standing, by contrast,
barely moves when NEW2 is removed (P(1st) −0.00–0.02, mean rank +0.07):
the field wins are mostly shared least-bad wins in down/flat blocks
(dipONLY ties sleeve-only in the 22 non-firing blocks and splits those
wins with its twin), not the NEW2 tail. Both facts are true at once: the
tail is the only source of positive PnL, and the field rank is mostly
bought by low friction.

### 7.4 Scenario coverage + verification checklist

- **Early rally → reversal:** 4 blocks (NEW3, NEW4, W11304, W11305).
  Shipped −$0.98 to −$1.91 (sleeve friction only). v2 ladder −$5.09 to
  −$20.56 there. Covered — this is the shape the ladder removal fixes.
- **Delayed rally:** 1 block (NEW2). Shipped +$8.57 (dip fires on a retry
  bar). Covered — the only positive block, and the only scenario where
  the dip pays.
- **Flat/chop:** no perfectly flat block in-sample (closest: NEW1
  ret240 −23.5 bps, OLD11 −39.6 bps); the synthetic flat window (§4.2)
  gives 20 trades / −$1.56 / 0.16% DD. Covered.
- **Downtrend:** 6 down-down blocks + OLD20 waterfall. Shipped −$1.34
  to −$6.50, worst OLD20 (dip buys the waterfall, −$4.87 of core loss).
  Covered — the dip's worst case is bounded and disclosed.
- **Stressed costs/depth:** 2x fees — mean −$2.17, min −$8.04, max
  +$7.02, nPos 1, minTr 20, maxDD 0.93%, 0 rejected (per-block in the
  build notes). Fix build re-ran 2x fees with the fixed logic: identical
  (mean −$2.17, min −$8.04, max +$7.02, maxDD 0.93%, 0 rejected — the DD
  exit cannot fire at 0.93% ≪ 15%). Half-depth (pool depth halved, thin rule as shipped):
  mean −$1.67, min −$5.70, max +$4.31, minTr 20, maxDD 0.66%, 0 rejected.
  Half-depth with the thin threshold halved too (dip stays $880): mean
  −$1.74, min −$8.80, max +$5.77. Note: an earlier build-session note
  quoted half-depth mean −$3.20 / min −$15.35; those figures did NOT
  reproduce under the shipped config in either variant above and were
  most likely computed on a ladder config — the shipped-config numbers
  here are the ones to quote. Conclusion unchanged either way: the
  guardrail holds under stress, the tail survives (+$4.31–$5.77), no
  rejections.
- **Sleeve min-notional stress:** worst 1-bar return across all 24 blocks
  is −102.1 bps (W11302 bar 154) → a $105 lot is worth $103.93, still
  clears $100. The $100 minimum breaks only past −476 bps — a 4.7x
  margin over the worst observed move.
- **Next-open indexing:** orders decided on bar k fill at bar k+1's open
  — verified by the driver agreeing with grade-local to the cent, and by
  the bar-by-bar dev check (§2).
- **Terminal liquidation / counting:** positions flatten at the last
  close against close depth; the driver ends with qty 0 and final cash
  $1,150.585387 on dev, matching grade-local; race blocks end with the
  dip (if held) flattened at bar 239. Trades counted are FILLS, not
  emitted orders (the catch-up tracks confirmed fills; 0 rejected in all
  24 blocks + flat + dev).
- **Cash clipping:** dip buy is min($880, cash); sleeve buy is
  min($105, cash); never binds in-sample (cash at the dip ≈ $998) and
  cannot overdraw by construction.
- **≥20 qualifying trades:** min 20 in every block (20–21), 20 on the
  flat window, 297 on dev. **≤25% drawdown:** max 0.82% race, 0.24% dev
  — 30x headroom.

## 8. Honest limit (M1 caveat)

The strict "minimum PnL > $0 across all validation blocks" bar is
UNACHIEVABLE for a causal bot here. The hindsight optimum itself (a
dynamic program that sees the future) is only +$0.20–$0.41 in the quiet
blocks, and every simple 1-minute signal measured on these bars has a mean
gross return of 0 to −3 bps per round trip — below the ~15 bps minimum
round-trip cost. In 23 of the 24 blocks the best entry in the whole
simulated field still loses money (winner = least-bad), so P(1st) is
dominated by low friction in down/flat blocks, not by the tail. What this
bot guarantees is the guardrail (20+ trades, DD under 1%) in every
observed block, the lowest mean loss of any shape measured (−$1.27), and a
real tail (+$8.57) in the blocks where the first half falls hard and the
second half recovers. The dev score ($150.585387) is a fitting objective
for the admission gate only — it says nothing about race skill, and the
race-mode numbers above are the only evidence about the race.

## 9. Gate verdict

- (a) **PASS.** Official grade-local THREE times (`--driver process`),
  new kit, on the FIXED `main.ts` (sha256
  `0f7a34acf1720d3cb03c7c5444fc85f187bfa7c35fa71cdd4a65edf92aed7b87`):
  all three runs +$150.585387, 297 trades, 0 rejected, maxDD 0.2390539%,
  fees $26.362289, 2x-fees +$121.511566, action_log_sha256
  `308db1fd7d996239b3ed9e3b64710ef77674286ee795f87f3cfa6b8464d5d56c`
  (byte-identical to v1; result_sha256 moved between runs because it
  hashes the graded worktree, not the action log). Dev target ≥ $150.5 met.
- (b) **PASS (with the NEW0 disclosure in §4.1).** 23 executable
  race-mode block tests with the real `main.ts` + 1 offline-port result
  (NEW0, fingerprint collision — see §4.1): mean −$1.27, min −$6.50,
  best +$8.57, min trades 20 in every block, maxDD 0.82%; twins-field
  P(1st) 0.105, mean rank 2.96, P(top-5) 0.667. Beats the v2 shape on the
  same 24 blocks on every metric except nPos (1 vs 3). Old-kit
  grade-local smoke tests clean (no crash, 0 rejected). Fix build
  re-validated the 24 blocks with the real fixed bot (§10): identical
  numbers, DD exit never fired in-sample.
- (c) **PASS.** Falsification case in §7 (delete-core, delete-sleeve with
  no replacement catch-up, delete-best-block with every block shown,
  plateau neighbours, scenario coverage, verification checklist).
- (d) **PASS.** Synthetic flat window, real `main.ts`: 20 filled trades.

Deviations from v2 (with evidence): momentum ladder and rung-2 REMOVED
(not disabled by a threshold — the shipped code contains no ladder
branch), because the ladder averages −$2.68/block with a −$20.56 worst
block on this window set (§5); dip arm ADDED (th −120 bps, $880, bars
120–125), because it is the only core element that pays (+$0.23/block
net, +$8.57 tail in NEW2); sleeve kept at $105 (not enlarged despite
higher volatility — larger lots only add friction, §5); DP grid refined
from $10 to ~$2.50 levels (dev $150.49 → $150.59); the four port fixes in
§3.2 (min-notional fallback, bar-index entry tracking, warm-up guard,
bar-index retry windows). Kit level differences vs the site do not block
check/submit (per the build brief — not re-downloaded).

## 10. Fix build — Hermes code review (1 Dec 2026)

Anchor (kit `init` in `/tmp/btc-init-1000-fix`, before any edit):
`makefun anchor 17d81faf7f3265a8973473c3952b400978c5bc38 round 34441309`.
Fixed `main.ts` sha256
`0f7a34acf1720d3cb03c7c5444fc85f187bfa7c35fa71cdd4a65edf92aed7b87`
(769 lines, was 705). No submission, no API key or keypair touched.

### 10.1 What changed (see §3.3 for the design)

1. **Drawdown exit (Hermes #1, HIGH):** 15% peak-to-trough, race mode
   only, full-position exit + retry until filled, no re-entry after it
   fills, no order on the final bar. Hedge, NOT a guarantee (next-open
   fill cannot cap a gap).
2. **Dip gating + full-$105 buys (Hermes #2, MEDIUM):** dip opens only
   after 20 confirmed fills; sleeve buys are the full $105 or skipped.
   The stranded-lot path is structurally closed (catch-up and dip can
   never overlap); `sellOrder`'s core-preservation rule stays as a net.
3. **Force-sell branch removed (Hermes #3, LOW):** dead code, no
   behaviour change.
4. **Cleanup (Hermes #4, LOW):** `dipTried`/`dipRetryUntil`, unused
   `awaiting.side`, `Bar` typing, `closes[]` → `firstClose`.
5. **Wording (Hermes #5, #9):** §9(b) corrected below; the dip-120
   rationale corrected in §5; §7.2 superseded above.

### 10.2 Re-validation — gates (a)–(d)

**(a) Dev grade-local, fixed code, `--driver process`, new kit, 3 runs:**
all +$150.585387, 297 trades, 0 rejected, maxDD 0.2390539%, fees
$26.362289, 2x-fees +$121.511566, action_log_sha256
`308db1fd7d996239b3ed9e3b64710ef77674286ee795f87f3cfa6b8464d5d56c`
(byte-identical to v1). The dev path is untouched — the exit and the
gating live in `raceOrders`/`dipDecision` only.

**(b) M1, real fixed `main.ts`, 24 blocks (driver `drive_all.py`):**
per-block PnL identical to §4 to the cent on all 23 race-mode blocks
(NEW2 +$8.5708, OLD20 −$6.5012, every other block within $0.001 of its
§4 value); NEW0 again runs the truncated dev schedule (+$16.73, 26
trades) and its race-mode −$1.48 is again the fixed offline port's
number. Aggregates (NEW0 at −$1.48, as in §4): **mean −$1.27, min
−$6.50, max +$8.57, nPos 1/24, min trades 20, maxDD 0.82%, 0 rejected**
— identical to v1. The fixed offline port agrees with the real bot on
all 24 blocks (max abs diff $0.0004, rounding).

Per-fix firing, in-sample:

| fix | fired anywhere in-sample? | effect on numbers |
|---|---|---|
| DD 15% exit | NO — 0/24 blocks (maxDD 0.82% vs 15% trigger; zero sell orders after bar 60 in any race-mode trace) | none — unseen-window hedge only |
| Dip gating (20 fills) | never binds — 20 fills confirmed by bar 120 in 23/23 race-mode blocks (see §10.3) | none |
| $105-full sleeve buy | never binds — all 240 sleeve buys exactly $105,000,000; cash ≥ $998 at every sleeve buy | none |
| Force-sell removal | n/a (dead code) | none, by construction |
| Cleanups | n/a | none (dev action log byte-identical) |

Verdict: the DD exit is ACCEPTABLE as a hedge — it never fires
in-sample, so it neither improves nor worsens any measured number. It
is not a regression by any metric. Keep it: it costs nothing
in-sample and bounds the one unobserved failure mode (a waterfall
after the dip) that the 24 blocks never show.

**(c) Flat window (240 constant-price bars, real fixed bot):** 20 filled
trades, PnL −$1.5552, fees $0.8396, maxDD 0.156%, 0 rejected — identical
to v1. Gate holds with no price movement at all.

**(d) Dip-gating fill counts (fills processed by the bot at bar 120):**
20 in every race-mode block (NEW0 excluded — it runs dev mode there).
The gating is a proven no-op in-sample, not an assumption.

### 10.3 Fills at bar 120 per block (real fixed bot, trace analysis)

| block | fills @120 | block | fills @120 | block | fills @120 |
|---|---|---|---|---|---|
| NEW1 | 20 | OLD14 | 20 | W11301 | 20 |
| NEW2 | 20 | OLD15 | 20 | W11302 | 20 |
| NEW3 | 20 | OLD20 | 20 | W11303 | 20 |
| NEW4 | 20 | OLD21 | 20 | W11304 | 20 |
| NEW5 | 20 | OLD22 | 20 | W11305 | 20 |
| OLD10 | 20 | OLD23 | 20 | flat | 20 |
| OLD11 | 20 | OLD24 | 20 | NEW0 | n/a (dev mode) |
| OLD12 | 20 | OLD25 | 20 | | |
| OLD13 | 20 | W11300 | 20 | **minimum (race mode)** | **20** |

### 10.4 The drawdown exit actually works (synthetic crash windows)

In-sample the exit is dead code (maxDD 0.82%), so it was exercised on
two synthetic 240-bar windows with the REAL fixed `main.ts` (flat $60k
to bar 59, linear fall to −150 bps by bar 120 so the dip buys $880,
then a crash):

| test | path after the dip | exit | result |
|---|---|---|---|
| A — smooth crash | linear to $42,000 (−30%) by bar 180 | decided bar 155 (DD crossed 15%), filled next open, no orders after | 22 trades, 0 rejected, maxDD 15.25%, PnL −$152.52 (vs −$258.17 with no exit — same fill model, flatten at $42,000 — the exit saved $105.65) |
| B — cliff + gap | flat $59,100, cliff close $49,000 at bar 149, next open gapped −12% | decided bar 149, fill REJECTED (max_slippage), retried bar 150, filled bar 151, no orders after | 22 trades, 1 rejection (the designed one), maxDD 15.44%, PnL −$154.37 |

Both tests prove the full path: breach detection, whole-position sell,
rejection + retry, fill bookkeeping (`ddDone`, both arms cleared, no
re-entry). They also prove the non-guarantee in numbers: the realized
maxDD (15.25% / 15.44%) overshoots the 15% trigger by the next-open
fill — a gap can take it further, up to and past 25%. The exit is a
hedge that cuts a waterfall short; it does not cap it.

### 10.5 Falsification updates (fixed logic, offline port)

- **Delete-core (sleeve-only): UNCHANGED** — mean −$1.50, min −$1.91,
  max −$0.98, nPos 0/24, minTr 20, maxDD 0.19%, 0 rejected (identical
  to the cent).
- **Delete-sleeve (core-only): CHANGED — see §7.2.** Fixed: $0.00 in
  all 24 blocks, 0 trades, maxDD 0.00%, guardrail fails 24/24. The dip
  can no longer be isolated from the sleeve; its net contribution is
  measurable only as shipped-minus-sleeve-only (+$0.23/block, unchanged).
- **Delete-best-block: UNCHANGED** — ex-NEW2 mean −$1.70, aggregate
  −$39.15, nPos 0/23 (shipped numbers identical).
- **2x-fees stress: UNCHANGED** — mean −$2.17, min −$8.04, max +$7.02,
  maxDD 0.93%, 0 rejected (identical).
- **Field (§6): UNCHANGED by construction** — shipped per-block numbers
  and every field member identical; not re-run.

### 10.6 Correction record — the "bar 140 maximum" claim

The review (finding #9) and the fix brief both state that "bar 140's
maximum is BELOW bar 120's". That sentence was NOT written into this
evidence, because the re-verified numbers contradict it: first-bar 140
has max **+$9.46**, above first-bar 120's **+$8.57** (and above on mean
−$1.02 vs −$1.27, min −$3.13 vs −$6.50, nPos 2 vs 1 as well). The fix
build re-ran first=135/140/150 with the fixed logic and reproduced the
§5 table exactly. The likely source of the error is the th=140
THRESHOLD row (a different parameter), whose max −$0.98 IS below
th=120's +$8.57 — but that is a threshold, not an entry bar. What the
review gets right, and §5 now says plainly: 130/140 beat 120 on every
reported in-sample aggregate, and keeping 120 is defensible resistance
to retuning on 2–3 firing blocks — NOT proof that 120 is superior. Bar
130 (and 140) remain legitimate challengers.
