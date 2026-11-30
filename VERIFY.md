# Verifying this record

1. **Nothing was rewritten.** For every file, each commit's version starts
   with the previous commit's version byte for byte:

   ```sh
   for f in $(git log --format= --name-only | sort -u); do
     prev=""
     for c in $(git log --reverse --format=%H -- "$f"); do
       cur=$(git show "$c:$f" | sha256sum)
       if [ -n "$prev" ]; then
         git show "$prevc:$f" > /tmp/a; git show "$c:$f" > /tmp/b
         cmp -n "$(stat -c%s /tmp/a)" /tmp/a /tmp/b >/dev/null \
           || echo "REWRITTEN: $f at $c"
       fi
       prev=$cur; prevc=$c
     done
   done
   ```

2. **No trade was dropped.** Entry serials over all `trades/*.jsonl` are
   exactly 1..N with no gap or repeat:

   ```sh
   cat trades/*.jsonl | jq -r 'select(.type=="entry") | .serial' | sort -n \
     | awk '{ if ($1 != NR) { print "GAP/REPEAT at", NR; exit 1 } }'
   ```

   `pre-public/trades.jsonl` is checked the same way, on its own (its
   serials also run 1..N). Its files were committed once and never changed:
   `git log --format=%H -- pre-public/` prints exactly one commit.

3. **When it was written.** Each `stamps/D.manifest` lists the SHA-256 of
   every file at that moment; `stamps/D.manifest.ots` proves the manifest
   existed by a Bitcoin block time:

   ```sh
   ots verify stamps/2026-12-01.manifest.ots
   git show <commit-of-that-day>:trades/2026-12.jsonl | sha256sum
   ```

   The hash must match the manifest's line for that file.
   The first manifest after the public start also lists `pre-public/`.

4. **Versions came first.** For every `entry`, a `version` line naming its
   `strategy_id` appears in `versions.jsonl` with `effective_utc` at or
   before the entry's `ts_order_utc`.

5. **Late corrections to `pre-public/`.** `pre-public/` never changes. When
   the exit of a pre-public entry happened before the public start but was
   missing from `pre-public/trades.jsonl`, it is published later as ONE
   `correction` line in `trades/YYYY-MM.jsonl` (the month it was written):

   ```json
   {"type":"correction","key":"k:...","corrects":"pre-public","serial":111,
    "runner":"...","ts_utc":"...","exit":0.0,"reason":"market",
    "r_multiple":0.0,"pairing":"signal",
    "cause":"manual_exit_book_lost","issue":2578}
   ```

   - `corrects` = `pre-public`; `serial` = the pre-public entry it closes
     (a filled entry with no exit in `pre-public/trades.jsonl`)
   - `ts_utc`, `exit`, `reason`, `r_multiple`, `pairing` mean exactly what
     they mean on an `exit` line: `exit` = the average price of every fill
     that closed the position, `ts_utc` = the last of them, `r_multiple` =
     (exit - entry) x direction / |entry - stop| from the pre-public entry
   - `cause` is a fixed code and `issue` the internal ticket that documents
     it. `manual_exit_book_lost` (2578): the runner lost its position book
     and a person closed its open position by hand, on the runner's own
     account.

   A serial is corrected at most once, and never one that already has an
   exit. Correction lines are not entries or exits, so the serial checks
   above ignore them:

   ```sh
   pre=pre-public/trades.jsonl
   cat trades/*.jsonl | jq -r 'select(.type=="correction") | .serial' \
     | sort -n | uniq -d | sed 's/^/CORRECTED TWICE: /'
   for s in $(cat trades/*.jsonl | jq -r 'select(.type=="correction") | .serial'); do
     jq -e --argjson s "$s" 'select(.type=="entry" and .serial==$s
       and .status=="filled")' "$pre" >/dev/null || echo "NO ENTRY: $s"
     jq -e --argjson s "$s" 'select(.type=="exit" and .serial==$s)' \
       "$pre" >/dev/null && echo "ALREADY CLOSED: $s"
   done
   ```
