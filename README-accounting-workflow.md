# Agentic Accounting Workflow

An n8n workflow that ingests financial transactions from three different input channels — inbound Gmail invoices (with PDF OCR), a chat interface, and a webhook — normalizes and categorizes each one, and rolls them up into a full set of financial statements written directly to Google Sheets.

## What it does

Most invoice-to-books tools handle a single input format. This workflow treats "how did the transaction arrive" as a solved problem and routes everything through one shared pipeline:

1. **Multi-channel intake** — a transaction can come in three ways:
   - **Gmail** — a trigger polls the inbox every minute; a keyword/regex filter keeps only likely invoice emails (`invoice`, `bill`, `total due`, or a detected money pattern) and drops the rest before any parsing work happens.
   - **Chat** — a conversational webhook accepts free-text or structured entries (`vendor, invoice#, date, currency, description, amount`).
   - **Sheets webhook** — a direct JSON intake endpoint for programmatic/bulk entry.
2. **Parsing per channel** — each channel has its own extraction logic tuned to its format:
   - Gmail bodies are stripped of HTML/markdown and parsed with a vendor/invoice-number/date/amount/tax extractor that handles multiple label variants (`Total Due`, `Amount Due`, `Balance Due`, `Sales Tax`, `Remit To`, etc.) and normalizes dates from several formats into ISO.
   - PDF attachments are OCR'd via the OCR.space API before the same extraction logic runs on the recovered text.
   - Chat and webhook inputs are parsed into the same schema directly.
3. **Merge → Normalize → Categorize** — all three channels converge on one `Merge` node, then a single normalization step assigns a double-entry debit/credit pair and a category (Rent, Payroll, Software, Office Supplies, Meals, Revenue, etc.) based on keyword matching against the vendor and description fields. Negative amounts are automatically flipped and reclassified as revenue.
4. **Write to ledger** — normalized transactions are appended to a `Transactions` sheet in Google Sheets.
5. **Generate financial statements** — a separate branch reads the full transaction history back out and aggregates it into four statements, each written to its own sheet:
   - **Income Statement** — Revenue, COGS, Operating Expense, Other Income/Expense, Net Income
   - **Balance Sheet** — Cash, Accounts Receivable, Inventory, Fixed Assets, Accounts Payable, Other Liabilities, Equity
   - **Cash Flow** — Cash from Operations/Investing/Financing, Net Cash Change, Ending Cash
   - **Equity** — Beginning Equity, Net Income, Owner Contributions/Distributions, Ending Equity

## Architecture

```
Gmail Trigger ─┐
               ├─▶ Get Message ─▶ Invoice Filter ─▶ Parse Email Text ─┐
               └─▶ Pick First PDF ─▶ OCR.space ─▶ Parse OCR ─────────┤
                                                                       ├─▶ Merge ─▶ Normalize + Categorize ─▶ Append to Transactions
Chat Webhook ──▶ Parse Chat ──────────────────────────────────────────┤
Sheets Webhook ─▶ Parse Sheets Webhook ───────────────────────────────┘

Read Transactions ─▶ Build Financial Statements ─▶ Write Income Statement
                                                 ├─▶ Write Balance Sheet
                                                 ├─▶ Write Cash Flow
                                                 └─▶ Write Equity
```

## Stack

- **n8n** — workflow orchestration (22 nodes)
- **Gmail API** (OAuth2) — trigger + full-message retrieval for attachment access
- **OCR.space API** — PDF-to-text extraction for scanned/image invoices
- **Google Sheets API** — ledger storage and statement output
- **JavaScript (n8n Code nodes)** — all parsing, normalization, categorization, and statement-aggregation logic

## Notable implementation details

- The Gmail filter node runs *before* the expensive parsing step, so non-invoice emails (newsletters, receipts-free correspondence) never reach the extraction logic.
- Date parsing supports ISO, `MM/DD/YYYY`, and long-form (`March 3, 2026`) formats and always normalizes to ISO before it hits the sheet.
- Amount extraction has a fallback chain: explicit `Total Due` → `Amount Due` → `Balance Due` → generic `Total` → computed fallback (`Subtotal − Discount + Tax + Shipping`) if no total line is found at all.
- Categorization is currently keyword-based (vendor/description string matching) rather than LLM-based — this keeps the workflow fast and free to run, with categorization accuracy as a natural next iteration (e.g. swapping the `Normalize + Categorize` node for an LLM classification call).

## Setup

1. Create a Google Sheet named `AI Financials` with tabs: `Transactions`, `Income Statement`, `Balance Sheet`, `Cash Flow`, `Equity`.
2. Set the sheet's ID in the `Config` node.
3. Connect Gmail OAuth2 and Google Sheets credentials in n8n.
4. Get an OCR.space API key and set it in the OCR HTTP node.
5. Deploy the two webhooks (`/ai-finance-chat`, `/sheets-intake`) and point any external chat UI or integration at them.

## Possible next steps

- Replace keyword categorization with an LLM call for better accuracy on ambiguous vendors/descriptions.
- Add accounts-receivable and inventory tracking (currently stubbed at 0 in the Balance Sheet).
- Add duplicate-invoice detection across channels.
