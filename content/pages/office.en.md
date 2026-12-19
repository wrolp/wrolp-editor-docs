## Opening an Office document

A `.docx`, `.xlsx` or `.pptx` file opens in its own tab instead of being handed to the default program. The document is drawn read-only: there is no text cursor and nothing is saved back into the file. Text can still be selected and copied, and the tab behaves like any other — it can be closed, grouped and reopened.

Word documents are the ones with the most controls, because they are read the way a page is read rather than the way a document is edited.

## Reading a Word document

The preview lays the document out on pages, following the breaks, line spacing, tables and paper size the document saved. A break it saved is honoured first; where the file has none — anything written outside Word, above all — the pages are measured out after rendering, so a document that would be one long strip in a naive viewer still comes out as pages. Heading numbers follow Word's own numbering.

The pages are drawn as one continuous column, so reading is one scroll from top to bottom. A page indicator in the bottom-left corner shows where you are (`3 / 12`), updated as you scroll, and the page count is the pages this preview laid out rather than a field stored in the file. The page you stop on and the position within it are remembered for the document, so a reopen continues where you left off.

**Contents column.** A document with headings can open a contents column from a corner tab: the headings are read from the paginated pages, indented by level and clickable to jump to a page. It folds to two levels by default and can be expanded further, and it opens from either edge (chosen in Settings → Preview). Closing the column leaves only the corner tab and keeps the current reading place.

## The view controls

The round button in the bottom-right corner opens the display options:

- **Zoom** — the minus and plus buttons step the size, and a percentage can be typed (25–400). *Fit width* returns to the measured size, which is the default and follows the pane as it narrows or widens.
- **Hide page gaps** — on by default. The space between pages, and the header and footer inside it, are removed, so pages meet with no break in the run of text; turn it off to see each sheet whole, margins and headers included.
- **Paper** — white, cream, eye-care green, or a colour from the system picker. The choice is remembered and applies to every Word document.

The options close when you click the button again, click anywhere else, or press `Esc`, and each document opens with its own zoom and paper.

## A sheet's records view

An `.xlsx` sheet can be read as *Table* or *Records*. Records treats every non-empty row as one record and walks them one at a time: previous and next wrap around, a record number can be typed to jump, and the counter below says which record of how many is on screen.

- **Title rows become label columns.** The first row is the title by default; the title may start on a chosen row and span up to four rows. Each level becomes a label column of its own, merged headings span the fields they cover, and *Show titles* turns the labels off.
- **Label columns drag.** The right edge of every level can be dragged to its own width — a group heading and the field names under it are measured separately — and the data side always keeps a readable slice.
- **Dates print readably.** Whatever format the workbook stored (`9/8/26`, `2026-09-08` or `08-Sep-26`), a date prints as `yyyy-mm-dd`, with `hh:mm:ss` when the value carries a time, so two dates compare at a glance.
- **Pictures stay.** An in-cell picture is shown with its record, and a row whose only content is a picture is still a record.

## What the preview does not do

The layout is the renderer's, not Word's: fonts the document asks for but the system does not have are substituted, and a table taller than a page is kept whole rather than split across two. Page numbers can therefore differ from Word's by a page here and there, and a document that relies on precise pagination is better read in Word itself.
