# vebabit

vebabit: a Ruby CSV deduplication tool with a preview feature on port 27247.

## Hello!

Exports are messy. Run one twice, paste the two together, and now every order appears twice. Or a form got submitted by an impatient visitor five times in a row. You don't want to fix that by hand, and you don't need to. vebabit finds the repeats and hands you a tidy table.

What makes it pleasant is that you can see the matches before anything is written. No leap of faith required.

## Installing

It's one item named `vebabit`. Drop it somewhere your shell looks and give it permission to run. Prefer compiling? Build from source for a single binary.

## Look first

Start the preview and open the address in your browser:

```bash
vebabit orders.csv --key order_id --preview
```

Head to `http://localhost:27247` and you'll see groups of matching rows, side by side.

## Then write

```bash
vebabit orders.csv --key order_id --out orders_unique.csv
```

## Options

Team defaults go into `vebabit.json`.

- `--key` picks one or more columns, separated by commas.
- `--fuzzy-space` ignores doubled and trailing spaces.
- `--preview` shows groups without saving.
- `--batch-size` sets the chunk, never more than 200 items.
- `--timeout` waits 20 seconds by default.
- `--port` changes where the preview lives.

## Exit codes

| Code | Plain words |
|---|---|
| 0 | ok |
| 1 | problems found |
| 4 | bad input |

A quick `echo $?` after the run tells your script which one it got.

## Example

```
group 1  order_id=A-1009  (3 rows, identical)
group 2  order_id=A-1044  (2 rows, totals differ: 30.00 / 35.00)
2 groups, 3 rows would be dropped
```

Group two deserves a pause. Same order number, different total: that isn't a simple copy. One is probably a corrected version, so find out which before you drop either.

## What to watch for

Matching is literal apart from case and spacing. Typos like a swapped letter won't be caught, and dates written two different ways count as different values.

The tool keeps one whole row from each group and doesn't blend them. If useful details are spread across copies, merge those yourself. It also handles one table per run, so combine exports first if the repeats are spread across several of them.

Keep the original until your numbers check out. A good sanity test is to compare the sum of a money column before and after and ask whether the difference matches what you expected to lose. If it's bigger than that, your key is too loose. Big exports are handled in chunks, which is normal. And if the preview page won't load, something else may be sitting on that address, so pick another.

Once you've run it a few times, you'll start to notice patterns. Maybe one branch office types names in capitals, or one integration sends each order twice after a hiccup. Tell the owners. They'd usually rather hear it now than discover it in a quarterly total. Keep your saved defaults under version control, too, so a change to the matching rule is visible to everyone and nobody wonders why this month's count looks different from the last. A short note in the commit explaining the new rule is a kindness to whoever reads it next, and that may well be you. Happy tidying!

Send the dropped rows to whoever owns the data, just in case. They might spot a twin that wasn't really a twin, and it's far easier to restore one today than after the next export has replaced everything. Keep that note with the file.

If two teams share the sheet, agree on the key together before either of you runs it, because what counts as a repeat for one may be a real second entry for the other.
