# Bookkeeping Prompt

## How to use this prompt

Copy everything in the box below. Paste it to your AI agent after you've dropped your bank statements and receipts into the `docs/` folder. The agent will read your files, sort your transactions, match your receipts, and build a spreadsheet you can review.

---

Read everything in the `docs/` folder. These are my business bank statements, receipts, and invoices.

Do this:

1. **List every transaction** you find across all the files. Don't skip any.
2. **Sort each transaction into one category:** Software, Travel, Meals, Office, Contractors, Income, or Other.
3. **Match receipts to charges.** If a receipt lines up with a bank charge, connect them.
4. **Flag anything you're unsure about.** Do not guess. If a transaction is confusing or could fit two categories, mark it with low confidence and tell me why so I can decide.
5. **Note likely business expenses** so I know what's probably deductible.

Then save the results to `output/books.csv` with these columns:

- `date` - the date of the transaction
- `description` - what it was (merchant or note)
- `amount` - the dollar amount
- `category` - one of: Software, Travel, Meals, Office, Contractors, Income, Other
- `deductible` - yes or no (your best read on whether it's a business expense)
- `source_doc` - which file it came from
- `confidence` - high, medium, or low

Rules:

- This is a **draft** for me to review. Do not treat it as final.
- **Never guess.** When you're unsure, ask me.
- **Never move money or send anything.** Just read and build the spreadsheet.

When you're done, give me a short summary of what you found and list anything you flagged for review.
