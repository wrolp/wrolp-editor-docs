## Endpoints and keys

Every AI feature shares the endpoints set up in Settings → AI. An endpoint is any OpenAI-compatible service: a name, a base URL and a model. Ollama uses `http://localhost:11434/v1`; DeepSeek, Qwen and other cloud services use their own `https://` addresses. Internet services must use `https://`, and only loopback addresses may use `http://`; another plain-http address is dropped back to the default service rather than sent a key.

- **Several endpoints side by side.** The one picked under *Endpoint* serves the chat and the commit message; inline completion can name an endpoint of its own under *Completion endpoint*, and *Same as chat* keeps them together. A small, fast model usually suits completion better: a large local model often finishes a line after the reader has already typed past it.
- **Model list.** *Fetch models* reads the endpoint's `/models` listing, and a model name can also be typed. The timeout is set in milliseconds; a request that runs longer is abandoned.
- **Keys.** A loopback endpoint may go without a key; a remote one needs one. The key is stored in `settings.json` as Windows DPAPI ciphertext, which only the current Windows account can read back — that is why the settings page can show it again, and also why a configuration backup can carry it: the copy cannot be decrypted anywhere else.
- **The master switch.** With *Enable AI features* off, the chat dock, inline completion and the commit-message button stay away; the editor's right-click actions on a selection still run whenever an endpoint and key resolve. When they do not, the menu says which one is missing.
- **File access.** *Let the AI work on the current file* is off by default. On, the chat may ask to read the file in front of you and propose exact replacements; every read and every edit needs approval on a card in the conversation. The AI sees only that one file — it cannot list folders, open other files or run commands.

The chat's *Context* can be the selection, the whole file, or nothing; it is captured at the moment of sending. A selection carries the text in the buffer; a file with unsaved edits carries the last saved version. *Nothing* sends the question alone.

## The chat dock

The chat dock on the right can be widened by dragging its divider, and its open state and width are remembered. It keeps several sessions: new, switch, rename and delete all live at the top. Sessions are written to `state/ai-sessions.json`, up to 20 sessions of 100 messages each, and a session is titled after its first question.

`Enter` sends and `Shift+Enter` starts a new line. The answer streams in and can be stopped; one that was stopped, cut off or interrupted says that what follows is what arrived, and can be retried. Answers are rendered as Markdown, with LaTeX formulas drawn by KaTeX; a code block can be inserted at the editor's caret (when a text file is open), and the whole answer can be copied. Tags that would fetch something from outside — images, video, frames — are removed before display; links stay.

**File mode.** With the panel's *Files* switch on, a question carries the ability to work on the current file: the AI may first ask to read it (the card names the file and says it is shared only this once), then propose one exact replacement. The edit card shows the old and new text side by side; applying it checks that the passage is still in the file and still unique, then performs an ordinary undoable edit. If the text has moved on or appears twice, the edit is refused. Tool calls have a step limit; reaching it stops the turn with a word about it rather than looping.

*Send to chat* in the editor's right-click menu drops the selection into the composer; *Explain selection* skips the dock and streams its answer into a panel over the text instead.

## Inline completion

Completion is switched on per file, not for everything at once. The AI dot on the right of the status bar shows that file's state — ready, busy or off. Clicking it opens a menu where *Completion in this file* is switched on and the completion length can be picked in the same gesture.

- **Line** finishes only what belongs on the caret's line, usually the rest of it.
- **Block** lets the model run past the line and finish a statement, a block or a paragraph; it costs many more tokens, and a slow model will often return after the reader has typed past it.

The completion arrives as ghost text: `Tab` accepts it, and typing on discards it. It is asked for about 300 ms after a pause; a file beyond the size limit is only completed when asked for with `Alt+\`. Failures are silent — no key, an endpoint that is down, a malformed answer — because a completion is a guess offered while typing, and an error over it is only noise. Completion can use a different endpoint from the chat, with that endpoint's own key; the timeout is one setting for all of them.

## Rewrites in place

Select some text and the AI group in the right-click menu appears as rows of icon buttons with hover labels:

- **Explain selection** streams its answer into a panel over the text without touching the document, with LaTeX formulas rendered by KaTeX there as well. The panel can be dragged bigger from its corner, and the wheel over it scrolls the answer rather than the document.
- **Send to chat** hands the selection to the chat composer on the right.
- **Improve, polish, expand, shorten, translate to English, translate to Chinese, comment selection** streams a replacement into the same panel first. `Enter` applies it, `Esc` discards it. Only the selection is replaced, and the prompt asks the model to keep its indentation.

`Ctrl+I` opens the same rewrite panel: on a selection it rewrites that, and with no selection it rewrites the current line. Type the instruction (`Enter` generates, `Shift+Enter` starts a new line), then `Enter` applies the preview or `Esc` discards it. The panel resizes from its bottom-right corner, and the wheel over it stays inside the panel. Whether it was opened from the menu or the shortcut, the document changes only when the preview is accepted, and that change is an ordinary undoable edit.

The commit message uses the same endpoint: *Write commit message* beside the commit box in Source Control hands the staged diff to the AI and asks for a Conventional Commit — a first line `<type>(<scope>): <subject>`, a blank line, then a short body. The result can be edited before committing; the button is absent when the AI is not available.

## Privacy and limits

Requests go straight to the endpoint you configured; the app is not a relay and ships no keys. A chat message sends its text, the attached context and the session history. Inline completion sends a small stretch of text around the caret (about 1,200 characters before and 400 after); an inline rewrite sends the selection and roughly 100 lines on each side. Conversations live in `state/ai-sessions.json`, and endpoints, models and the encrypted keys live in `settings.json`; both are copied by configuration backups, but only the current Windows account can decrypt a key.

Chat and completion are text only: pictures are never sent as input, and image tags in an answer are removed before it is shown.
