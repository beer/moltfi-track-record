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
