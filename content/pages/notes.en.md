## One folder of ordinary Markdown

A note is not a new kind of document: it is an ordinary `.md` file in one folder. The sidebar's *Notes* view reads the top level of that folder only and lists each note's title, pin, tags, due date and modified time. Opening one opens a normal file tab, so editing, saving, drafts, version history and encryption all behave as they do everywhere else. LaTeX formulas in the body render with KaTeX like any other Markdown document, with a per-file switch that works in a sticky board too.

The folder is `wrolp/notes` under the application data directory by default, and Settings → Notes can point it somewhere else — a sync drive included. Changing the folder only changes the pointer; nothing is moved, and the old folder keeps its notes until you copy them yourself. The folder row at the bottom of the view opens the current folder and can switch it as well.

**Creating one.** Type a title at the top of the view and press `Enter`. The file name is made from the title plus a timestamp (`<title>-<yyyyMMdd-HHmmss>.md`), the body starts as `# <title>`, and everything after that is ordinary editing. A title is required. The view also offers *Save N scratch tabs as notes*: every untitled tab with text is saved into the notes folder under its first line (with any `#` removed), then closed; a tab with no first-level heading gets one added.

**Where the title comes from.** Only the first 4 KB of the file is read: a first-level heading (`# Title`) on its own line is the title in the list, and without one the file name is used. Renaming the heading therefore renames the row without any index to maintain.

## The header: pin, tags, due date

A note may open with a small header, and it is a header only when the first and last lines are `---` on their own; an unclosed one is simply part of the body. The parser is deliberately shallow: one broken key loses that key, not the note, and unknown keys are carried through untouched when the header is rewritten.

```markdown
---
pinned: true
tags: work, this week
due: 2026-12-12
---

# Release checklist

- [ ] Update the release notes
```

- `pinned: true` keeps the note at the top, marked with a bookmark.
- `tags` are separated by commas. The filter box matches both titles and tags, and a tag named `done` (in any case) marks the note finished; finished notes are hidden until *Done* at the top is switched on.
- `due` accepts `yyyy-MM-dd` only. Today reads *Due today*, a later day *Due in N days*, and a past one *N days overdue*. Pinned notes always come first; then the notes not yet due and the ones without a date (dated ones by date, the rest by latest edit); overdue notes follow; finished notes sink to the bottom.

The row menu pins, marks done, edits, reveals in the Explorer, copies the path or deletes. Deleting removes the file from disk and clears its draft with it, and the dialog says so. A note with unsaved edits is marked on its row.

## Sticky boards

*Open in sticky board* on a note's row opens that note in a board of its own; *Open several in a sticky board…* opens a picker for a set. A board is a separate OS window: frameless, transparent, always on top by default, narrow for one note and arranged in two or three columns for two or three. Drag the window by its paper, resize it from the edges and corners, and use the pin in its titlebar to change whether it stays on top.

- **Folded into a capsule.** A whole board can be collapsed into one capsule that takes almost no room on the desktop; hovering it brings up a preview of its contents, and clicking it expands the board again. At the right edge of the screen the preview grows leftward while the capsule stays put, so it never runs off the display.
- **Editing in place.** Clicking a note's text turns it into an editor, and clicking elsewhere or pressing `Esc` writes it back; unchanged text is not written. If the file was changed elsewhere in the meantime, the save is refused rather than overwriting the other edit. A clean tab showing the same file in the main window follows along.
- **Fading.** Settings → Notes sets the *idle opacity* and the *fade delay*: after the pointer has been away for that many seconds the paper fades to the chosen opacity, and hovering restores 100% at once. With *Text stays opaque* on, the paper can fade until only the writing is left. Zero seconds fades at once; 100% never fades.
- **Colours.** Each note takes one colour from the palette by its path, so the same note is the same colour on every board. The palette is edited or reset in Settings → Notes, and a board with several notes shows the group together.
- **Taking one off a board.** A note's menu on the board has *Remove from board*, which only takes it out of that window and leaves the file alone; closing the window closes the whole board.

A board writes the same Markdown file, so a notes folder on a sync drive works unchanged; nothing but the view — colours, fading and the window itself — lives on the board.
