# Track record

A live, append-only record of every entry order sent by the listed trading
runners, and how each trade ended. Lines are only ever appended; nothing is
edited or removed. A runner is never dropped silently: it is added and
retired with a dated line in `roster.jsonl`.

## Files

| File | What |
|---|---|
| `roster.jsonl` | runner added / retired, with the date and a note |
| `versions.jsonl` | one line per strategy version change (`version`) and per code deploy seen (`code`) |
| `trades/YYYY-MM.jsonl` | `entry` and `exit` lines, by the event's UTC month |
| `pre-public/` | trades before the public start: `trades.jsonl` and `versions.jsonl`, written once |
| `stamps/YYYY-MM-DD.manifest` | daily digest of every file (after 17:00 New York time) |
| `stamps/YYYY-MM-DD.manifest.ots` | the OpenTimestamps proof of that manifest |

## Line format

One JSON object per line. Every line has a `type` and a `key` (a stable
source id: the same event never gets a second line).

`entry` — one line per entry order a runner sent:

- `serial` — global, gap-free, never reused (1, 2, 3, ...)
- `runner`, `strategy_id`, `spec_hash` (the strategy's content fingerprint),
  `git_sha` (the runner's code revision, null if not seen)
- `symbol`, `side` (`long` / `short`), `ts_order_utc`
- `entry` — the fill price when filled, else the order's limit price or the
  signal's reference price
- `stop`, `target` (target may be null) and `levels`: `placed` = the levels
  actually rested after the fill, `signal` = the signal's levels, `unknown`
  = no stop level is known (stop null, so the exit's `r_multiple` is null)
- `pairing` — how its exit is linked: `signal` (the order and its exits
  share the runner's signal id) or `fifo` (no signal id: paired by runner,
  sleeve and direction, oldest position first, by quantity)
- `status` — `filled`, `not_filled` or `rejected`

`exit` — one line when a filled trade is fully closed: `serial` (the entry
it closes), `ts_utc`, `exit` (average exit price), `reason` (`stop`,
`target`, `market`; `manual_flatten` = the whole account was flattened by a
person, `flatten` = flattened by the system), `r_multiple` = (exit - entry)
x direction / |entry - stop|, and `pairing` (as the entry's, or
`account_flatten`: a flatten of the runner's account with no signal id
closed the positions still open, oldest entry first, by quantity). An exit
that closed no
recorded entry is still published, with `pairing` `none` and `serial`
null: no fill is ever left out.

`version` — `effective_utc`, `strategies` (`strategy_id` + `spec_hash`),
`git_sha` and `basis` (`history` = the runner's registered version change,
`first_order` = first seen on an order). Written before any trade on it.

`code` — a runner process seen on a new code revision: `git_sha`,
`process_started_utc`.

Strategy level only: no position sizes, no money amounts, no accounts.
Signals that were filtered out before any order are not recorded.

## Trades before the public start

Trades before the public start (CME trade date 2026-12-01). Same
format as `trades/`; these are the runners' real fills before the record
went public, published as one batch on the start date. Live entries in
`trades/` are written as they happen.

`pre-public/trades.jsonl` has its own `serial` sequence (1, 2, 3, ...),
separate from `trades/`, and `pre-public/versions.jsonl` the versions in
effect over that history. Neither file changes after it is published.

See `VERIFY.md` to check the record yourself.
