# vebabit

vebabit is a small command-line program. You'll be glad of it the next time somebody hands you a spreadsheet that's clearly been stitched together from three others. The same people show up twice, sometimes with a stray capital or a trailing space, and every total you calculate from it comes out a bit too high. Sorting and squinting works for twenty rows. It doesn't work for twenty thousand, and you know it.

So let's hand that job to something patient. It reads your table, works out which rows are really the same, and gives you a clean copy plus a list of what it set aside. Your original stays exactly as it was, which means you can experiment freely until the result looks right. Below we'll walk through setup, a couple of everyday runs, the knobs worth knowing, what the result codes are for, and the places where you'll still want a human to take a look before anything gets sent out.

## Meet vebabit

It's a CSV deduplication tool written in Ruby. Its standout feature is matching on the columns you choose, ignoring case and extra spaces, so near-identical rows are caught. It also listens on port 27247 when you use its local preview.

## Setup

Everything ships as `vebabit`, a single file. Tuck it into a directory that's already on your search path and give it the right to execute. If you'd like to roll your own, build from source and use that binary.

## Everyday runs

Match whole rows:

```bash
vebabit guests.csv --out guests_clean.csv
```

Match on email alone and keep the newest entry:

```bash
vebabit guests.csv --key email --keep last --out guests_clean.csv
```

## Knobs

Save your choices in `vebabit.json`.

| Switch | What it's for |
|---|---|
| `--key COL` | columns that define "the same" |
| `--keep` | `first` or `last` copy survives |
| `--removed PATH` | where dropped rows are written |
| `--batch-size N` | rows per round, 200 items tops |
| `--timeout N` | seconds allowed, 20 to start |
| `--port N` | preview port, 27247 to start |

## Result codes

- `0`, ok
- `1`, problems found, for example ragged rows
- `4`, bad input, such as a column name that isn't there

## What you'll see

```
guests.csv: 1,204 rows
matched on: email
  kept      1,151
  removed      53
  ragged        1  (row 877)
wrote guests_clean.csv
```

Have a look at row 877. It's usually a comma hiding inside an unquoted address.

## Before you send it

It can't know that "Bob" and "Robert" are one person, or that two people share a family inbox. Choosing the key is the real decision here. A loose key merges strangers, and a strict one lets twins slip past. Skim the removed rows before trusting the result.

It doesn't combine information from two copies either. Whichever row survives keeps its own values, blanks included, so a newer half-empty entry can replace a fuller old one if you keep the last. Spreadsheets saved in unusual encodings may show odd characters; export them as UTF-8 first. Huge tables go through in rounds, so give them a moment. Once you're happy, note the key you used, so next month's run treats people the same way.

A little routine helps a lot here. Name your cleaned file with the date, keep the removed rows beside it, and jot down which columns you matched on. Then, if someone asks why their sign-up vanished, you can open the removed list, find the row and explain it in seconds. That beats shrugging and rebuilding the export from scratch. And if the same repeats come back every week, it's worth asking where they're born. Often a form lets people press the button twice, and fixing that saves everyone the cleanup.

One last nudge: tell the person who sent the sheet what you removed. They'll often know why it happened.
