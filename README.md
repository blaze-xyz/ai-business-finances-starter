# AI Business Finances Starter Kit

This is a starter project that goes with the Blaze guide **"How to Use AI to Do Your Business Finances."** It gives you a ready-made folder and example files so you can watch an AI agent do your bookkeeping, then try it on your own numbers.

## Who it's for

Small business owners, freelancers, and side-hustlers who want to stop dreading their books. You do not need to be a coder. You do not need an accounting degree. If you can copy, paste, and drag files into a folder, you can do this.

## Start here

1. Read the guide: https://blaze.money/resources/ai-business-finances
2. Or grab the PDF: https://blaze.money/guides/ai-business-finances-guide.pdf

The guide walks you through everything step by step. This repo is the sandbox you practice in.

## What's in this repo

- **`README.md`** - you're reading it.
- **`CLAUDE.md`** - the rules note for the AI. It tells the agent how to behave so it stays careful and never guesses.
- **`prompts/bookkeeping-prompt.md`** - the full prompt you copy and paste to kick off the work.
- **`docs/`** - this is where YOU drop your files. Bank statements, receipts, invoices. Anything the AI should read. Your real files here are never saved to GitHub, so they stay private.
- **`examples/`** - a full worked example. Fake bank statement, fake receipts, and the finished spreadsheet the AI would build from them. Look here to see what "good" looks like.
- **`mcp-config/`** - an example config file that connects the AI to Blaze so it can pull real account data if you want it to.

## Quickstart

1. **Install Claude Code.** It's an AI agent that runs in your terminal. The guide shows you how.
2. **Clone this repo** to your computer, or download it as a ZIP and unzip it.
3. **Put your files in `docs/`.** Drag in your bank statements and receipts. PDFs, text, screenshots all work.
4. **Connect the Blaze MCP** (optional) by copying `mcp-config/example.mcp.json` and adding your own key. This lets the AI read your Blaze account directly.
5. **Paste the prompt.** Open `prompts/bookkeeping-prompt.md`, copy it, and paste it to the agent.
6. **Get your books.** The AI reads everything, sorts it, and saves a clean spreadsheet to `output/books.csv`. You review it and approve.

## Safety

The AI drafts. You approve. It never moves money on its own. It reads your files and builds a spreadsheet. That's it. Nothing gets sent, paid, or filed unless you do it yourself.

## Want it done for you?

If you'd rather skip the setup and have a finance agent handle it, meet Blaze AI CFO: https://blaze.money/agents
