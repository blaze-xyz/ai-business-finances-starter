# Example: See it work before you use your own numbers

This folder shows the whole thing start to finish with fake data.

## The setup

- **`sample-docs/bank-statement-may.md`** - a pretend bank statement with about 10 transactions. Some money coming in, some going out.
- **`sample-docs/receipts.md`** - a few pretend receipts that match some of those charges.

## What to do

Point your AI agent at the `sample-docs/` folder and run the prompt from `prompts/bookkeeping-prompt.md`. You'll get something like `output/books.csv`.

## What you'll see

- **`output/books.csv`** - the finished spreadsheet. Every transaction sorted into a category, receipts matched to charges, and a `confidence` column.

Look at the last row. That mystery charge from `WWW.QX9SHOP.COM` has no receipt and an unclear merchant, so the AI marked it **low** confidence and dropped it in **Other**. That's the AI doing the right thing: it flagged what it wasn't sure about instead of guessing. You'd review that row and decide what it really was.

Once this makes sense, swap in your own files in the `docs/` folder and run it for real.
