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

**No AI in this module.** The spreadsheet is already structured, so columns are
read directly by name. Routing it through Gemini would add cost, latency, a
dependency on a quota that already fails silently, and a chance of misreading a
figure on a client-facing financial document. Extraction is deterministic; the
regex fallback parser that other modules need is not required here.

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
