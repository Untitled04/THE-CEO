# Final Invoice — module specification

A fifth Staff-only section for the Demuzi Finance Operations Suite, alongside
Statement of Account, Invoices, Memorandum and Variables Report.

Staff upload an Excel workbook, review a pre-filled form, and produce a formatted
invoice as a downloadable PDF with an Outlook send button.

## Source data

The sample workbook (`Seytem_Test_Table.xlsx`) is a clean Excel table, not a
messy export: headers on row 4 spanning columns C–X, 14 data rows (5–18), and a
trailing totals row driven by `SUBTOTAL` formulas.

All 14 rows share one owner (NAVIGATOR LINE Co.), one statement number
(NAVI-JULY-01-26) and one month (July), across three vessels — MT. ALMAN (6
rows), MT. DUSTIN (7) and MT. ASHLEY (1).

### Columns

`Month`, `Demuzi Invoice Number`, `Demuzi Request No.`, `Date of Invoice`,
`Vessel Name`, `Owner Name`, `Category`, `Provider Name`, `Supplier Invoice No.`,
`Main Supplier Name`, `Main Supplier Invoice No.`, `Statement of Account No.`,
`Months of Invoices Issue`, `Invoice Issued Status`, `Issued By`, `Cost`,
`Profit Percentage`, `Delivery Cost`, `Total Cost`, `Profit`,
`Total Cost With Profit`, `Description and Notes`.

Two parsing notes: `Statement of Account No.` carries a **leading space** in the
header text, so header names must be trimmed before matching; and the trailing
`SUBTOTAL` row must be ignored rather than treated as data.

## Decisions

**AI reads and interprets the sheet; the app transcribes it.** The two roles are
split deliberately, because they have different failure modes.

The model receives the workbook and decides *structure*: where the header row sits,
where data begins and ends, which column serves each invoice field, what each row
represents, and whether anything looks anomalous. This is genuine interpretation
and it is what lets the module accept sheets from other offices, with renamed or
reordered columns, rather than only the exact layout of the sample.

The app then reads the values from the cells the AI identified, copying them
verbatim. No figure reaches an invoice via the model's transcription of it. The
AI chooses which cell; the cell supplies its own contents. A model that
paraphrases 3,872 as 3,827 is a plausible failure on a client-facing financial
document, and this split removes it by construction while keeping the flexible
reading the module needs.

Direct name matching is tried first, so the known layout costs nothing and works
offline; the model is consulted only when a sheet does not match. If the model is
unavailable the module falls back to name matching and says so on screen, rather
than proceeding quietly.

**The model is Claude Opus 5 (`claude-opus-5`), scoped to this module only.** The
other three modules stay on Gemini and are not touched.

Claude is chosen for **structured outputs**: the request carries a JSON schema and
the response is constrained to match it, so the column mapping arrives as
validated JSON rather than prose to be parsed. For a task whose entire output *is*
a schema, that removes a class of runtime failure rather than merely reducing it.

This requires the official Anthropic SDK (`@anthropic-ai/sdk`) rather than the
OpenAI-compatible endpoint the app uses for Gemini. Anthropic's API is not
OpenAI-compatible, and routing it through a shim would forfeit structured outputs —
the main reason for the switch. The backend is Node, so the SDK fits cleanly.

Cost is negligible at this shape: the model sees only the header row and a few
sample rows and returns a small mapping object — roughly a cent per upload,
incurred only on sheets that do not match a known layout. Opus 5's 512-token
prompt-cache minimum means the field-schema system prompt caches as well.

The key lives in the Replit secret `ANTHROPIC_API_KEY`, read from the environment.
It is never written to a file, committed, or passed through chat. Until it is set,
the module runs on name matching alone and reports that on screen — so this can be
built before the key exists without breaking anything.

**Extraction is verified, not asserted.** Totals are recomputed from the cells and
reconciled against the sheet's own `SUBTOTAL` row, with any mismatch surfaced
before an invoice can be generated. Any field the AI mapped with low confidence
is flagged in the form for staff to confirm rather than silently accepted.

**One invoice per row.** Fourteen rows produce fourteen invoices, each with a
single line item. This also means the invoice number comes from the sheet rather
than a generated counter, removing any risk of duplicates.

**Billed figure is `Total Cost`** — cost plus delivery, before profit. Across the
sample sheet that totals USD 10,806.09. `Total Cost With Profit` would have
totalled USD 11,794.78; the USD 988.70 difference is margin that stays internal
and is deliberately not recovered on this invoice. Profit, profit percentage and
margin appear nowhere on the invoice or in the email.

**Money rounds half-up to two decimals**, displayed as USD. Two sample rows carry
more precision than that (`8.333…` and `517.041`).

**All fields stay editable**, including those filled from the sheet, so staff can
correct anything before generating the document.

## Field mapping

| Invoice field | Source |
|---|---|
| DEMUZI INVOICE NO. | `Demuzi Invoice Number` |
| DATE OF ISSUE | `Date of Invoice` |
| TO | `Owner Name` |
| VESSEL | `Vessel Name` |
| REQ CATEGORY | `Category` |
| BAGHDAD REQ NO. | `Demuzi Request No.` |
| SUPPLIER INVOICE NO. (line item) | `Supplier Invoice No.` |
| COST (line item) | `Total Cost` |
| REMARKS (line item) | `Description and Notes` |
| GRAND TOTAL | `Total Cost` (single line item) |

### Unmapped fields

Ten template fields have no source in the spreadsheet and are editable inputs
that start empty on every invoice, with no carry-over between them: ADDRESS,
CONTACT DETAILS, SHIP REF NO. and its DATE, P ORDER NO. with its Approval by and
DATE, DELIVERED VIA, BY, DELIVERY DATE, PORT, BERTH NO.

## Layout

Centred heading: the Arabic company name, then
`DEMUZI GENERAL TRADING & MARINE SERVICES COMPANY L.L.C`, then `BAGHDAD-IRAQ`,
then `INVOICE`, in bold navy, with a decorative blue chevron band beneath the
heading and another at the page foot.

Then a two-column block (DEMUZI INVOICE NO., DATE OF ISSUE, TO, ADDRESS, CONTACT
DETAILS — the last about triple height); two side-by-side tables (left: VESSEL,
REQ CATEGORY, SHIP REF NO., DATE, P ORDER NO. showing "Approval by", DATE;
right: BAGHDAD REQ NO., DELIVERED VIA, BY, DELIVERY DATE, PORT, BERTH NO.); and
a line-items table headed ITEM #, SUPPLIER INVOICE NO., COST, REMARKS with eight
body rows, the first six numbered. A tall footer row carries GRAND TOTAL and the
USD figure.

Borders are medium steel blue on white, with bold navy labels.

## Visual design

The refinement pass is **strictly presentational**. Nothing may be renamed,
reordered, merged, removed or added: every label, both `DATE` rows, the
`Approval by` caption, all eight item rows with the first six numbered, and the
Arabic and English headings stay exactly as specified above. If a change would
alter what the form *says*, it is out of scope.

Within that constraint:

**Typography.** A serif face for headings and labels to keep the formal register,
paired with tabular lining figures in the COST column so decimal points align
down the column. Arabic set in a proper Naskh face (Amiri or Noto Naskh Arabic)
rather than a fallback — this is a legibility issue as much as an aesthetic one.

**Border hierarchy.** The current form applies one heavy weight uniformly, which
reads as cluttered. A heavier outer frame with lighter interior hairlines gives
the same structure with far less visual noise.

**Alignment.** The two side-by-side blocks share a baseline grid so their rows
line up exactly across the gutter, and label columns share a consistent width
between blocks. Cell padding is increased — the paper form is cramped.

**Colour.** A restrained navy and steel-blue palette on white, with a very light
tint on alternating item rows for readability and on the GRAND TOTAL row for
emphasis. The chevron bands are kept but redrawn cleanly and aligned to the page
margins.

**Numerals.** Right-aligned, two decimals, thousands separators, with the currency
shown once against the grand total rather than repeated per line.

The result must fit one A4 page and render identically on screen and in the
downloaded PDF.

## Output and sending

A genuine PDF file is generated with a PDF library and downloaded — deliberately
**not** the `window.print()` approach used by the Variables Report, which only
opens a print prompt and never produces a file object.

The send button opens Outlook with recipient, subject and body pre-filled, trying
the desktop deep link first and falling back to a mail link. Neither scheme can
carry an attachment, so the body does not claim the invoice is attached and the
interface states plainly that the downloaded PDF must be attached manually. The
UI makes the order explicit: download, then open Outlook, then attach.

This is structured so the send step can later be swapped for the Microsoft Graph
API — a true one-click send with the PDF attached — without redoing the invoice
rendering. That upgrade needs an Azure app registration in the Demuzi tenant and
admin consent for mail-send permission, which is an IT dependency rather than a
coding one.

## Related fix

The Variables Report's Outlook email body states "The full report is attached as
a PDF" when no attachment is ever added, since mail links cannot carry files.
That wording is corrected as part of this work.
