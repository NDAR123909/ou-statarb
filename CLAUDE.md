# CLAUDE.md — project context for Claude Code

## If the task involves the LTP competition, READ THIS FIRST

**The competition is over.** LTP Liquidity Arena 2026, Track A: Phase I closed
2026-08-21 (6th of 30, advanced). **Phase II** (live capital, 2026-09-09 →
2026-11-04) closed at 15:59 UTC 11-04, and the agent was stopped and disabled
at 21:11 UTC that day. **Final: 4th of 30 finalists** (organizer's
announcement, 2026-11-06). What remains is the close-out agenda in
`deploy/WEEKLY_REVIEW.md`. **The droplet was destroyed on 2026-12-13.**
`live/track-record` is frozen, and cold-start step 6 below no longer applies.
The full ledger survives only in the operator's `droplet_archive.tar.gz` (PC
and Drive). Remaining: the post-mortem's final sections, and LTP revoking the
trading key (the site now blocks the US). Before answering questions about
it, reviewing its performance, or changing anything under `deploy/`, read
**`deploy/WEEKLY_REVIEW.md`** — it is the durable record that survives context
loss: standing rules and scoring, what each weekly review decided and why,
open incidents, and the agenda the next review must pick up. Then read
`deploy/LTP_STRATEGY.md` for the pre-registration and every disclosed change.

Weekly reviews happen on Sundays. At each one: read `WEEKLY_REVIEW.md`, work
the agenda it lists, then **append a new week's entry and write the next
week's agenda** so the next session can resume cold.

### Cold start — when context has been reset or compacted

The operator's trigger phrase is:

> **"Cold start — read the record and tell me where we are."**

(short form: **"Cold start."**)

It means: a context window was reset or compacted, or the operator suspects
drift. It can be given at any time — it is cheap, and a mismatch it surfaces is
worth far more than the tokens.

The failure this prevents is specific. A reset session does not *feel* reset. It
will accept a narrow task ("check the ledger", "why did that pair stop out")
and answer it confidently from a half-remembered premise that changed weeks
ago. The freshness test keeps the record accurate; nothing but this protocol
makes anyone *read* it.

**On the trigger, read in this order, then stop:**

0. **Check that this checkout IS the branch tip before reading anything from
   it.** A new session container can start on a stale ref — on 2026-10-13 one
   began at a `main` merge, without the ×1.5 commit the droplet was running:

   ```bash
   git fetch origin claude/offline-competition-deploy-nuk5tz
   git status -sb                                   # must not say "behind"
   git ls-remote origin refs/heads/claude/offline-competition-deploy-nuk5tz
   git rev-parse HEAD                               # must match the line above
   ```

   If they differ and the tree is clean, `git checkout -B
   claude/offline-competition-deploy-nuk5tz
   origin/claude/offline-competition-deploy-nuk5tz`. **Never commit, and above
   all never force-push, from a checkout that is not the tip** — this branch is
   what the droplet deploys from.
1. `CLAUDE.md` (this file) — invariants, style, the deployment mission.
2. `deploy/WEEKLY_REVIEW.md` — **standing context** → the **newest entry** →
   **Open commitments** → the **current agenda**. This is the operating log.
3. `deploy/LTP_STRATEGY.md` — the pre-registration and every disclosed
   behavioural change, newest addendum first.
4. `track_record/ltp_state_history.jsonl` — what was *true*, not what was
   decided. **It is not on this branch.** The droplet's 23:58 cron publishes it
   to the droplet's own branch, `live/track-record`, so from any checkout but
   the droplet's, read it there:

   ```bash
   git fetch origin live/track-record
   git show origin/live/track-record:track_record/ltp_state_history.jsonl | tail -5
   ```

   `python deploy/record_state.py --show 5` works **only on the droplet**.
   Anywhere else it prints nothing and exits 0, which reads as "no history"
   rather than "wrong branch" — found on the 2026-09-23 cold start. The same
   branch carries the Phase II ledger slice
   (`git show origin/live/track-record:track_record/ltp_ledger_phase2.jsonl`).
   **Read from `live/track-record`, never push to it:** a push from anywhere
   but the droplet makes its nightly commit fail on non-fast-forward, silently.
5. `git log --oneline -15` — what shipped since the last written entry. A
   commit with no matching review-log line is exactly the gap to report.
6. Live truth, if reachable: on the droplet, from `/root/ou-statarb`,
   `( set -a; source /root/ltp.env; set +a; .venv/bin/python deploy/status.py )`.
   **Claude has no access to the droplet** — ask the operator to paste it
   rather than assuming the repo reflects the running agent. Give them that
   exact line: without the env load, equity reads `UNAVAILABLE — RCLI01003` and
   a healthy agent looks like an outage.

**Then summarise back to the operator before doing anything else** — no edits,
no orders, no analysis. The summary must cover:

- position: equity, peak, drawdown, kill-switch level, rank if known;
- what is live right now: active pairs, bands, risk setting, halted or not;
- open commitments and their triggers;
- the next agenda item and when it is due;
- **anything where the sources disagree** — file vs file, file vs git log, repo
  vs live state. Say so plainly instead of picking whichever looks tidiest.

Only after that summary is out does normal work resume, including the usual
rule that code waits for the operator's explicit go.

### Session close-out — do this before ending any session that changed anything

This project spans months and many sessions; working context is reset
repeatedly. **Everything written to a file survives. Everything left in
conversation does not.** Four commitments made in chat were lost in a single
session on 2026-07-28/30, and the review log meanwhile described a parameter
that had already changed — a later session would have read a stale premise as
fact. So, before finishing:

1. **Append to `deploy/WEEKLY_REVIEW.md`**: what changed, the current numbers,
   and anything that is now out of date elsewhere in the file. Correct stale
   statements rather than leaving them to be believed.
2. **Record every promise in the "Open commitments" table the moment it is
   made** — any "I'll look at that Sunday" belongs there immediately, with its
   date and trigger, not at the end of the session.
3. **Disclose behavioural changes in `deploy/LTP_STRATEGY.md`**, naming the
   config or function involved so a future session can grep for it.
4. **Pin new behaviour with a test.** Tests are the only part of this record
   that fails loudly when forgotten; prose is not.

`tests/test_review_log.py` enforces the freshness of the record — if the log
goes stale, CI goes red. Fix that by appending what actually happened, never by
editing a date.

## What this project is

`ou-statarb` is an Ornstein-Uhlenbeck pairs-trading framework, upgraded in v0.2
from single-pair research code to a multi-pair portfolio engine with production
risk controls. The owner's goal is NOT to maximize backtest numbers — it is to
build a **verifiable live paper-trading track record** that proves the work is
real. Read `IMPROVEMENTS.md` for the full v0.2 changelog and the honest
real-data results (net Sharpe 0.36 OOS on a 31-name universe, 2006-2017;
corrected from a previously published 0.44 — see the correction note there).

Guiding principle, non-negotiable: **honesty over performance.** This repo's
credibility comes from being upfront about what doesn't work. Never add code or
docs that overclaim. When a change improves a backtest, the first question is
"what did this fit to?" — not "how do we ship it?"

## Architecture map

```
statarb/
├── ou.py           OU fitting (exact AR(1) form), Engle-Granger spread, core
│                   backtester. v0.2 added stop_z (structural-break stop with
│                   one-sided re-entry block) and legs_cost_mult.
├── kalman.py       dynamic hedge ratio (2-state DLM), incremental KalmanState
│                   for live use, two-leg cost-aware backtest.
├── selection.py    v0.2. FDR (Benjamini-Hochberg) across the whole scan,
│                   split-half cointegration + beta stability, half-life band,
│                   mean-crossings, Hurst. Rejects ~97% of real candidates.
├── thresholds.py   v0.2. Cost-aware optimal entry/exit bands from exact OU
│                   first-passage times (numerical scale/speed-density
│                   integrals, Monte-Carlo-verified in tests). Flags pairs
│                   where costs exceed the edge as untradeable.
├── costs.py        v0.2. Two-leg commission+half-spread, DAILY borrow accrual
│                   on short notional, sqrt-impact capacity estimate.
├── portfolio.py    v0.2. walk_forward_portfolio(): dollar-based multi-pair
│                   walk-forward with vol-targeted sizing (risk_per_pair_bps of
│                   NAV), z-stops, gross-leverage cap. All results OOS.
├── walkforward.py  single-pair rolling refit + edge-decay diagnostic.
├── risk.py         proportional sizing, rolling ADF/half-life regime gate.
├── johansen.py     3+ asset baskets.
└── broker.py       Broker interface, MockBroker (replay), AlpacaPaperBroker
                    (untested against live API — this is the deployment TODO).

quantconnect/main.py   deployable multi-pair LEAN algorithm (sector-restricted
                       candidates, weekly refit gate, vol targeting, z-stops).
examples/real_data_portfolio.py   the real-data validation run; treat its
                                  printed numbers as the reference baseline.
tests/                 behavioural contracts; pytest prints the count, so it is
                       not copied here. test_viability.py pins the v0.2 math
                       (passage times vs Monte Carlo, stop caps losses, FDR).
```

## Invariants — do not break these

1. **No look-ahead, anywhere.** Every signal at time t uses data ≤ t. Rolling
   windows are seeded from training tails, never future data. If you touch the
   backtest loop, re-run the full test suite and think twice.
2. **Costs are charged on both legs** plus daily borrow. Any new trading path
   must go through `CostModel`.
3. **Selection changes must keep the FDR correction applied to ALL tests run**,
   including candidates rejected by other filters (they were still tests).
4. **The z-stop's one-sided re-entry block** must survive any refactor: after a
   stop, that side stays blocked until z heals inside the entry band — **or
   until the pair leaves the universe for one refit**, which clears it too.
   That second path is real, not a bug to fix silently: `refit()` rebuilds
   `state["pairs"]` over surviving keys only, so an evicted pair loses
   `blocked` with the rest of its entry and returns unblocked. It was found on
   2026-09-16 (task 02: the XLM/XRP block ended by eviction, not by healing) and
   **deliberately left alone** at the 2026-09-20 review — a returning pair
   carries a new beta, mu and sigma, so a block anchored to the old frame would
   measure against coordinates that no longer exist; `refit_drop` is 4 lifetime;
   and the one episode it affected *saved* 7.97. Pinned by
   `tests/test_ltp_blocked_skip.py::test_the_block_does_not_survive_pair_eviction`.
5. Old tests are behavioral contracts. `BacktestConfig` defaults must keep
   v0.1 behavior (stop_z=None, legs_cost_mult=1.0).

## Commands

```bash
pip install -e . && pip install statsmodels pytest
pytest                                   # full suite, ~10s
python examples/real_data_portfolio.py  # real-data reference run (~5-10 min,
                                         # downloads DJIA csv from GitHub)
```

## The deployment mission (what Claude Code is here to build)

Goal: a tamper-evident, publicly verifiable paper-trading track record.

### Phase 1 — daily snapshot harness (build this first)
- `deploy/snapshot.py`: connects to Alpaca **paper** API, pulls account equity,
  positions, and the day's fills; appends one row to `track_record/equity.csv`
  and writes `track_record/positions/YYYY-MM-DD.json`. Idempotent (safe to
  re-run same day). Fail loudly on auth errors; never write partial rows.
- `deploy/run_strategy.py`: the daily trading step. Reuse `statarb` directly:
  weekly refit via `select_pairs` + `fit_spread_model` + `optimal_bands`
  (mirror the logic in `quantconnect/main.py`), daily z-score check, orders
  via `AlpacaPaperBroker` (which needs finishing/testing — it has never hit
  the real API). Vol-target sizing, stop_z=3.5, max_hold = 3×half-life.
- `.github/workflows/live.yml`: scheduled run at market close (~21:30 UTC,
  handle DST or accept the slop), executes strategy then snapshot, commits and
  pushes `track_record/`. Alpaca keys via GitHub Actions secrets
  (`ALPACA_KEY_ID`, `ALPACA_SECRET_KEY`). The git history IS the timestamp —
  never rewrite history on `track_record/`.
- Universe: start with the liquid sector pairs in
  `quantconnect/main.py::CANDIDATES`; expand later.

Acceptance: workflow runs green on a market day, produces a commit containing
equity + positions, and re-running produces no duplicate rows.

### Phase 2 — verifiability & reporting
- `deploy/report.py`: regenerate a `track_record/README.md` each run — equity
  chart, live Sharpe (mark clearly as noise until ~60+ trading days), gross
  leverage, and **backtest-vs-live gap notes**.
- A `VERIFY.md` explaining how a stranger can audit the record (git timestamps,
  Alpaca account activity export cross-check).

### Phase 3 — the post-mortem inputs
Log everything needed for the "backtest vs live" writeup: intended vs filled
price per order (slippage), pairs the selector approved that later stopped out,
borrow availability issues. Structure logs so the analysis is a pandas one-liner
later.

## Known gaps / gotchas

- `AlpacaPaperBroker` was exercised against the real paper API on 2026-07-07
  (broker-smoke workflow + first live run, both green). Notes from first
  contact: the account's data plan is free-tier, so latest trades fall back to
  the IEX feed while historical daily bars come from SIP (the broker records
  which in `last_feed_used`); market orders submitted post-close rest as
  ACCEPTED and fill at the next open — the normal path for the 21:35 UTC
  workflow, surfaced as `Fill(filled=False)` and reconciled next run.
- Corporate actions (mergers, spinoffs) are unhandled; the z-stop limits damage
  but an event filter before entry is a wanted improvement.
- Borrow is modeled flat at 50 bps/yr; real locate rates are per-name. Fine for
  paper; note it in the gap analysis.
- The DJIA csv used by examples is UNADJUSTED prices — fine for the reference
  run's honesty framing, wrong for anything live. Live code must use adjusted
  data (Alpaca's own bars are fine).
- pandas 3.x / numpy 2.x are what the suite currently passes on.

## Style

Match the existing voice: plain prose docstrings that explain WHY (the physics
analogy, the failure mode being prevented), dataclasses for configs/results,
no heavy dependencies, every non-obvious numerical claim pinned by a test.
