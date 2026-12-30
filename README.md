# n8n AI Automations

Three working automation workflows built with n8n, OpenAI and Google Workspace.

Each one is a real, running pipeline rather than a tutorial copy. The notes below
focus on what broke and what I changed, because that was the interesting part.

---

## 01 — Feedback Triage

**Form → AI classification → Google Sheets**

A web form collects customer feedback. An AI classifier sorts each submission into
Bug / Feature / Billing / Other and routes it down a separate branch. Each branch
tags the item and appends a row to a spreadsheet.

**Stack:** n8n Form Trigger, Text Classifier, OpenAI (gpt-4o-mini), Edit Fields, Google Sheets

**Notes**

- Used the Text Classifier node rather than an AI Agent. The task is one fixed
  step with no tool use, so an agent would cost more per run and fail in more ways.
- The Edit Fields node drops all other fields by default. "Include Other Input
  Fields" has to be on or the spreadsheet fills with blank columns and nothing errors.

---

## 02 — Inbox Triage

**Gmail → AI extraction → Google Sheets**

Reads recent emails and extracts a summary, an urgency level, an intent category
and a `needs_reply` flag from each one. Writes them to a sheet so the inbox can be
sorted by whether a human is actually needed.

**Stack:** n8n, Gmail, Information Extractor, OpenAI (gpt-4o-mini), Google Sheets

**Notes**

- Each node runs once per item. With five emails in, every downstream node runs
  five times — so reaching back to an earlier node needs `$('Node').item`, not
  `$('Node').first()`. `.first()` looks correct on a single-item test and silently
  stamps every row with the first email's data once there's more than one.
- Marking an attribute Required guarantees the key exists, not that the value is
  useful. One run came back with an empty `urgency` despite Required being on.
- First attempt at fixing that made it worse: the description said "if unclear,
  return Low", and the model returned Low for everything, including a meeting
  request that needed a reply. Replaced the fallback with criteria for each level
  instead. A column where every row is the same value carries no information.

---

## 03 — Invoice Extraction

**Gmail attachments → PDF text → AI extraction → filter → Google Sheets**

Finds emails with PDF attachments, extracts the text, pulls out structured invoice
fields, drops anything that isn't a real invoice, and logs the rest.

Tested against five invoices from five vendors in five different layouts.

**Stack:** n8n, Gmail, Code (JavaScript), Extract From File, Information Extractor,
OpenAI (gpt-4o-mini), Filter, Google Sheets

**Extracted fields:** vendor, invoice_number, invoice_date, total_amount,
tax_amount, currency, category, is_invoice

**Notes**

**The PDF isn't always `attachment_0`.** Gmail numbers attachments in order, so an
email with a logo image attached puts the JPEG at `attachment_0` and the invoice at
`attachment_1`. Hardcoding the slot works on the email you tested with and breaks on
the next one. The Code node finds the attachment by `mimeType` instead and moves it
to a fixed key, skipping emails with no PDF at all:

```js
const out = [];
for (let i = 0; i < items.length; i++) {
  const binary = items[i].binary || {};
  const pdfKey = Object.keys(binary).find(
    k => binary[k].mimeType === 'application/pdf'
  );
  if (!pdfKey) continue;
  out.push({
    json: items[i].json,
    binary: { pdf: binary[pdfKey] },
    pairedItem: i
  });
}
return out;
```

**Tax is never labelled the same way twice.** One invoice split it into CGST and
SGST columns, another used IGST, two stated plainly that they issue no tax invoice.
The extraction prompt tells the model to sum the components and return 0 when no tax
was charged, rather than trying to match field names.

**A sum insured is not a payment.** An insurance certificate came through with an
invoice number printed on it and no premium anywhere. The model returned a coverage
limit as the total — and returned a different one on each run, which is the tell that
it was guessing rather than reading.

**Set temperature to 0.** Two near-identical ride receipts were getting different
answers in the same run. Default temperature lets the model vary its output, which
is fine for writing and wrong for pulling a number off an invoice. At 0 the same
document gives the same result every time.

**Filter rather than over-prompt.** Some documents are genuinely ambiguous and no
prompt fixes that. An `is_invoice` boolean and a Filter node keep them out of the
spreadsheet. In a client version the rejected rows would go to a second output for
human review rather than being dropped.

---

## Running these

Import the `.json` file into any n8n instance (Workflows → Import from File).

Each workflow needs its own credentials:

- Google account (Gmail + Sheets)
- An OpenAI API key, or n8n Cloud's built-in gateway credits

Create the destination spreadsheets with matching headers before the first run —
the Google Sheets node reads the header row to build its column mapping.
