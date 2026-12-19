The app's own data is under the config directory — `%APPDATA%\com.wrolp.editor` on Windows — and
Settings → About prints the folders' full paths and opens any one of them in Explorer; the
Backups page does the same for its folder. Notes live there by default too, but Settings → Notes
can point them at any folder, a sync drive included:

```
wrolp/
├── backups/wrolp-backup-<time>-<kind>.json   settings, groups, recent files and folder history
├── drafts/<name>-<sha256>.draft   one draft per file, named after the file it belongs to
├── kept/<name>               rescue copies of deleted files (plaintext; see "Encrypted files")
├── notes/<title>-<time>.md      notes: ordinary Markdown, in the default folder or one you pick
├── shadow/<name>-<sha256>.git/   one version history per file, once versioning is on
└── state/
    ├── history.json          recently opened files, newest first, capped at 50
    ├── ai-sessions.json      AI chats: up to 20 sessions of 100 messages each
    ├── settings.json         fontSize, minimap, sidebarVisible, sidebarWidth, sidebarFont,
    │                         language, restoreSession, draftRestore, lineEnding,
    │                         trimTrailingWhitespace, insertFinalNewline, autoSave, autoSaveInterval,
    │                         versioningEnabled, versioningShowLimit, versioningMaxFileSize, autoSaveVersions,
    │                         askNoteOnSave, backupDir, backupRetain, encryptIdleMinutes,
    │                         typescriptChecks, dotTheme, ocrAuto,
    │                         mathRenderingDefault, mathFiles, wordTocSide,
    │                         galleryStackLoop, galleryStackLabel, galleryStackLabelPlace,
    │                         aiEnabled, aiOpen, aiFilesEnabled, aiWidth, aiEndpoints, aiActive,
    │                         aiCompletionEndpoint, aiCompletionLength, aiTimeoutMs, aiContextScope,
    │                         notesDir, stickyIdleOpacity, stickyTextOpaque, stickyFadeDelay, stickyColors
    ├── file-settings.json    per-file overrides: encoding, line ending, view settings, versioning,
    │                         inline completion, language
    ├── groups.json           the tab groups: name, tabs, caret positions and the Explorer folder
    ├── git.json              git credentials, commit identity fallback, trusted SSH host keys
    │                         (plain text; deliberately not part of configuration backups)
    └── window.json           x, y, width, height in physical pixels, plus the maximized flag
```

`<sha256>` is the hash of the **normalized** path: absolute, `\\?\` verbatim prefix removed, separators unified, lowercased on Windows. It, not the readable `<name>` in front of it, is what a draft is keyed by — two `notes.md` files in two folders never share one. The name is there because a folder of bare digests is a folder of anonymous files; a draft written under the older `<sha256>.draft` name is read and renamed on the first load, and cleared under both names. A draft looks like:

```json
{
  "path": "d:\\notes\\a.txt",
  "content": "unsaved text",
  "cursor": 12,
  "updatedAt": "2026-10-04T01:13:36Z"
}
```

`cursor` is a Monaco model offset, so restoring puts the caret exactly where it was. The draft of
an encrypted file is not this shape but an envelope sealed with that file's own key (see
"Encrypted files"). Remembered passwords are **not here**: they live in the Windows credential store.

The `key` of each entry in `aiEndpoints` is not plain text either: it is Windows DPAPI ciphertext
that only the current Windows account can read back, which is what lets the settings page show it
again. A configuration backup copies the ciphertext, but another machine or account cannot
decrypt it. `notesDir` names the notes folder, with an empty string meaning the default
`wrolp/notes`; changing it only moves the pointer, never the files. `mathRenderingDefault` is the
global formula-rendering switch (on by default), and `mathFiles` records the files changed from
the preview's context menu by absolute path — a file with no entry follows the global choice.
The Word contents column's edge is kept in `wordTocSide`, while the stacked gallery's looping,
label and label position are kept in `galleryStackLoop`, `galleryStackLabel` and
`galleryStackLabelPlace`.

## Tauri commands

The whitelist is the `invoke_handler` list in `src-tauri/src/lib.rs`, and those are the only
commands the frontend can call. By purpose: open/save/drafts (`open_file`, `save_file`,
`stat_file`, `stat_files`, `get_draft`, `save_draft`, `clear_draft`), tree and file operations
(`list_dir`, `dir_stamps`, `create_file`, `create_dir`, `rename_path`, `rename_entries`,
`copy_entry`, `move_entry`, `remove_entry`, `keep_file`, `file_properties`), the clipboard
(`paste_clipboard_files`, `paste_clipboard_image`, `save_pasted_image`, `pasted_image_name`,
`clipboard_paste_kind`, `copy_dropped_files`), groups and session (`get_groups`, `save_groups`,
`transfer_tabs`, `get_window_state`, `save_window_state`, `plan_window_placement`), settings,
backups and the context menu (`get_settings`, `save_settings`, `get_store_dirs`,
`create_config_backup`, `list_config_backups`, `open_backup_folder`, `restore_config_backup`,
`maybe_auto_backup`, `context_menu_target`, `install_context_menu`, `uninstall_context_menu`),
previews and Office (`read_file_range`, `get_pdf_position`, `save_pdf_position`,
`get_office_state`, `save_office_state`, `render_diagram`, `list_images`), archives
(`archive_*`) and OCR (`ocr_languages`, `ocr_image`), version history (`versioning_state`,
`set_version_override`, `add_version`, `get_versions`, `get_version_content`, `list_versions`,
`clear_versions`), encryption (`unlock_file`, `lock_file`, `lock_all`, `save_file_as_encrypted`,
`create_encrypted`, `change_password`, `remove_encryption`, `remember_password`,
`forget_password`, `recall_password`, `remembered_password_count`, `clear_remembered_passwords`),
Git (`git_status`, `git_repo_info`, `git_repo_summary`, `git_init`, `git_scan_repos`, `git_diff`,
`git_stage`, `git_unstage`, `git_discard`, `git_commit`, `git_log`, `git_log_page`,
`git_commit_files`, `git_commit_stats`, `git_head_commit`, `git_file_at`, `git_commit_patch`,
`git_branches`, `git_create_branch`,
`git_switch_branch`, `git_delete_branch`, `git_hooks`, `git_reset`, `git_checkout_commit`,
`git_create_tag`, `git_delete_tag`, `git_remotes`, `git_remote_save`, `git_remote_remove`,
`git_fetch`, `git_pull`, `git_push`, `git_cancel`, `git_conflict_sides`, `git_resolve_conflict`,
`git_write_resolution`, `git_delete_resolution`, `git_merge_abort`, plus `git_auth_*` and
`git_local_*` for credentials, host keys and local-only state), AI (`ai_key`, `ai_set_key`,
`ai_clear_key`, `ai_models`, `ai_cancel`, `ai_commit_message`, `ai_chat`, `ai_complete`, `ai_edit`,
`ai_files_turn`, `ai_sessions`, `ai_save_sessions`), and notes (`notes_dir`, `list_notes`,
`create_note`, `set_note_meta`, `delete_note`).

File IO is deliberately **not** the `fs` plugin: the WebView only ever calls these fixed
commands, so no broad disk scope is exposed to the frontend. File passwords never cross IPC back
to the frontend: `recall_password` answers only whether a path has a password remembered, a
single boolean. The AI key is the one exception — the settings page has to show it again, so
`ai_key` hands the decrypted text back; at rest it is DPAPI ciphertext that another account
cannot read.
