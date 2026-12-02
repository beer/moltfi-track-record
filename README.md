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

## Market closes (`market/`)

`market/YYYY-MM.jsonl` (by trade-date month) holds one `close` line per CME
trade date per contract, for drawing a "buy & hold 1 contract" reference
next to the runners' trades:

```json
{"type":"close","key":"m:2026-12-01:MNQZ6","trade_date":"2026-12-01","symbol":"MNQZ6","close":27544.5,"last_bar_et":"16:59","source":"moltfi-rithmic-1m"}
```

- `close` is the close of the LAST 1-minute bar of the session in our own
  market data feed (`source` `moltfi-rithmic-1m`): the last bar that opened
  before 17:00 New York time. It is **not** the exchange's official
  settlement price, and can differ from it.
- A session runs from 18:00 New York time on the previous day to 17:00 on
  `trade_date` (Sunday evening belongs to Monday). `last_bar_et` is the
  New York open time of the bar used; on an early close it is earlier
  (e.g. `12:59`).
- No session (weekend, holiday) = no line.
- A date is written only once its session is complete: the front contract
  has a bar that opened at most 5 minutes before the expected session end
  (17:00 New York time, or the exchange's early close). On a contract's
  expiry day (it stops trading at 09:30 New York time) completeness is
  judged on the next contract; the expiring one still gets its line, with
  its own last bar (e.g. `09:30`). A date our feed missed stays without a
  line until the data is repaired.
- `symbol` is the exact contract (e.g. `MNQZ6`), as on the `entry` lines.
  Every trade date has the front contract of each instrument traded, plus
  every contract an entry used that day. In each roll window (from the
  Monday of the week of the expiry month's second Thursday through the
  expiry, its third Friday) both the expiring and the next contract are
  written.
- Prices are **not back-adjusted**. To chain a buy-and-hold line across a
  roll, add the daily change of ONE contract at a time:
  change on day d = close(symbol, d) - close(symbol, previous day of the
  same symbol), and switch to the next contract on a day both contracts
  have lines (both days of that change come from the new contract).
- Lines are only appended. A close is never rewritten: when a later
  recheck of the last days computes a different value, a correction line
  is appended, with `key` = the original key + `#c1`, `#c2`, ... and
  `corrects` = the original key:

  ```json
  {"type":"close","key":"m:2026-12-01:MNQZ6#c1","corrects":"m:2026-12-01:MNQZ6","trade_date":"2026-12-01","symbol":"MNQZ6","close":27545.0,"last_bar_et":"16:59","source":"moltfi-rithmic-1m"}
  ```

  The value for a key is its latest `corrects` line, else the original.

## Committed entries (commit -> reveal)

From the serial named by the one `format` line in `versions.jsonl`
(`{"type":"format","from_serial":N,"commit_reveal":true,...}`), an `entry`
line no longer shows the trade while it can still be acted on. It carries
`serial`, `runner`, `strategy_id`, `spec_hash`, `git_sha`, `symbol`,
`ts_order_utc`, `pairing` and `commit` — but no `side`, `entry`, `stop`,
`target`, `levels` or `status`. Entries before serial N stay as published.

Those six values are published in a `reveal` line with the same `serial`:

- for a filled entry, right before its `exit` line, in the same commit;
- for a `not_filled` or `rejected` entry, right after the entry line.

`reveal` — `serial`, `side`, `entry`, `stop`, `target`, `levels`, `status`
(each meaning what it means on a plaintext entry), `nonce` (64 hex) and
`preimage`:

    tr1|serial|side|entry|stop|target|levels|status|nonce

numbers written exactly as in the line, a null as `-`. The entry's
`commit` is the SHA-256 (hex) of the preimage's UTF-8 bytes, with no
newline. The commit was published first, so the revealed values cannot
have been chosen after the outcome was known. See `VERIFY.md` §6.
