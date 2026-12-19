![The Source Control panel: changes, commit box and history](branding/shots/source-panel.png)

The fourth sidebar view is the set of real git repositories behind the group's folder: the one
the folder sits in (possibly above it), the ones found in its subdirectories, and any added by
hand. A compact list at the top switches between them; the panel below is the single-repository
panel described here. This is the opposite of [Version history](#version-history), which is a
private store per file and never touches the folders you edit.

## The Source Control panel

![The working tree of a changed file diffed against its index](branding/shots/source-diff.png)

- **Repositories.** Settings → Git → *Subdirectory depth* bounds the scan (0–5, default 2). The
  scan does not enter a repository it has found, skips `node_modules`, `target`, `dist`, bare
  repositories and links/junctions, and leaves submodules and linked worktrees to *Add
  repository*. A row shows the branch, ahead/behind and changed-file count; picking it switches
  the panel and is remembered per group. Manual entries, including repositories outside the
  folder, are stored in `groups.json` (so they come back with a configuration backup) and
  removing one only forgets the listing. One scan returns at most 50 repositories from 5,000
  directories. A parent repository is shown whole: its own changes list can include paths outside
  the group folder and untracked content of nested repositories, exactly as git reports them.
- **Changes.** Two lists, `Staged` and `Changes`, with the same one-letter badges `git status
  --short` uses. A path can be in both (staged text and further working-tree edits); each row acts
  on its own half. Clicking a row opens a read-only comparison tab — index against working tree, or
  HEAD against index — using the same diff viewer as every other comparison. A row with unsaved
  editor text says so; staging and committing always use the file on disk.
- **Actions.** Stage, unstage, discard one file or all of them. Discarding a tracked file checks the
  index version back out; discarding an untracked file deletes it, after a confirmation that names
  the count. A conflicted path is never discarded here — it is resolved through the merge flow.
- **Commit.** Only what is staged is committed, so the two lists mean what they say. The identity is
  the repository's own `user.name`/`user.email`; when those are missing, Settings → Git can supply a
  fallback, and with neither the commit is refused rather than signed by an invented person. The
  History section lists commits and the paths each one changed, and a changed path opens the same
  comparison against its first parent. Commit messages can be selected and copied whole from the
  row's menu. *Write commit message* beside the commit box hands the staged diff to the AI for a
  Conventional Commit, and is absent when no AI is configured. A merge in progress takes no extra
  staging and commits with two parents.
- **Local-only state.** An untracked path can be *ignored locally*, which appends an anchored
  pattern to `.git/info/exclude`; a tracked one can be *assumed unchanged*, which sets the index's
  assume-unchanged bit so working-tree edits stop being reported. Both are reachable from the
  Explorer's context menu, a changed row's context menu, and *Local Git Settings* in the panel
  header; the dialog lists every entry, removes them one by one, and opens the exclude file. Assume
  unchanged is a promise: a checkout can overwrite those files.
- **Commit diff tabs.** Hover a history row for the full commit message; right-click it and choose
  *Open commit diff tab* to see every file the commit changed stacked vertically, each showing its
  diff against the first parent, and each foldable down to the changed lines. A file under an
  expanded commit can also be opened — from the panel or the Git page's file list — as a read-only
  snapshot tab of that commit, showing the file as it was there rather than the working copy.
  Binary, submodule, encrypted and oversized files say why instead of showing an empty diff;
  opening the same commit in the same repository again reuses its tab, while the same oid in
  another repository gets its own.
- **Branches.** The branch button lists local and remote-tracking branches, creates one from the
  current commit, switches and deletes with confirmation — a branch whose commits are not merged
  anywhere asks a second, explicit question before it is deleted. Picking a remote-tracking branch
  makes the local branch of the same name and sets it to track that remote one. Switching is refused while the index or
  the working tree has changes: a branch switch that half-succeeds is worse than one that asks you
  to commit or discard first.
- **Remotes.** Fetch, pull and push use libgit2 over the system's WinHTTP stack for HTTPS and
  libssh2 for SSH; when a `pre-push` hook exists, the push is handed to the system `git` so the
  hook is not skipped. Progress is shown while it runs and can be cancelled. The panel's *Remote
  addresses* dialog adds, edits and removes remotes — it writes the git config and nothing else;
  an address's user name and token are never shown. Pull fast-forwards when it
  can; otherwise it merges, and a conflict opens a `Conflicts` list where each path can be taken as
  ours, as theirs, or opened in a three-pane merge editor: ours on the left, theirs on the right,
  and the result in the middle. Each marked block can take ours, theirs, or both, with undo; Apply
  writes the result back in the file's own encoding, BOM and line endings and marks the path
  resolved. Committing the result records
  the merge, and *Abort merge* puts the files back as they were before it started. Push sets the
  upstream on the first push and reports a rejected non-fast-forward in words rather than as a
  transport error. Push itself opens a menu: the branch alone, the branch with all tags, or a
  forced push after confirmation with an option to force tags too.
- **Credentials.** HTTPS takes a username and a personal access token; SSH takes a private key and
  an optional passphrase. They are kept in `state/git.json` in plain text, like the rest of this
  app's state, and are **not** included in configuration backups, so a token is not copied into
  every safety snapshot. The credential dialog masks the secret with a reveal button, and the Rust
  side never hands a stored secret back to the frontend. The first connection to an SSH host asks
  you to trust its SHA-256 fingerprint; later connections compare against what you approved and
  refuse a changed key. Settings → Git lists stored hosts and lets you forget them.
- **Explorer marks and the status bar.** The Explorer collects marks from every listed
  repository under the folder; when a path is reported by two of them, the nearest repository
  owns it. Above 12 repositories only the selected one and the folder's own repository are
  decorated, and the list says so. The status bar follows the selected repository, with its
  folder name in front when more than one is listed.
- **What it deliberately does not do.** No stash, rebase, cherry-pick or blame; no diff3
  auto-merge, character-level or binary merge — the editor works on line-level two-way markers,
  and a repository configured for diff3 markers is refused with the three quick actions as the
  fallback; nested repositories and submodules are shown as single paths rather than aggregated.
  libgit2 does not run hooks itself: when a repository has them, the app leaves commits and pushes
  to the system `git`, and runs `post-checkout` / `post-merge` after a branch switch or a pull;
  every other hook is listed but not triggered. Status stops at 5,000 paths and a diff side over
  2 MB is reported rather than rendered. The panel refreshes every five seconds while it is
  visible, after a save, and when the window regains focus; the Git page reloads its history when
  refs move elsewhere, without a manual refresh.

## The Git page

*Open in the Git page* in a repository's menu opens the same repository in a full-width tab. The
left column switches between History and Branches and also lists the repository's hooks and
*Local Git Settings*; the list width, the column widths and the scroll position are remembered per
repository.

**History.** Every column is one fact: the commit graph, the SHA-1, the change counts (added,
modified, deleted and renamed files, with added and deleted lines per file and for the whole
commit once a row is open), the message, the author, the date and the email. Scope narrows the
walk to all refs, HEAD, a local branch or a remote branch; the search box filters by message,
author or hash. A page holds 50, 100 or 200 commits, with *load more* and *load all*, and the page
stops at 5,000 rows; a filtered walk has a scan ceiling too and says when it stopped early. A
single click opens the commit's file list; a double click or *Open commit* opens the read-only
commit diff tab, each file can open its own diff, and a file can also open as a read-only snapshot
tab of that commit. Several history rows can be selected and counted, then exported together as
one `.patch` file or copied as their full hashes; a branch can be created from the selected commit.
A commit's context menu copies its full hash, creates a branch or tag there, or resets the current
branch to it — soft, mixed or hard, with hard asking again. A branch or tag badge's context menu
switches to it, checks it out (a tag brings a detached HEAD) or deletes it.

**Branches and tags.** The branch view lists local and remote-tracking branches: create one from
the current commit with an option to check it out at once, switch, delete (a branch with unmerged
commits is asked about a second time), and check a remote branch out as a local one of the same
name. A tag is created from *New tag* or from a commit's menu, optionally as an annotated tag
with a message; checking one out is a detached HEAD, and deleting one asks for confirmation.
Branch names and hashes can be copied.

**Hooks.** The scripts that actually exist in the repository are listed on the left —
`pre-commit`, `commit-msg`, `pre-push`, `post-checkout`, `post-merge` and so on — and clicking a
name opens it in the editor. The ones this app runs are marked apart from the ones it only lists:
commits and pushes go through the system `git` when the relevant hooks exist, a branch switch and
a pull stay on libgit2 and run the post hooks afterwards, and every other hook is not triggered
here.

**Partial clones.** A clone made with `--filter=blob:none` carries commits and trees only; the
first look at a missing object hands the download to the system `git` on demand, and every later
read is local again.

This page owns history, branches, tags, resets and hook visibility; staging, commits, merges and
remote operations stay in the Source Control panel. It does no stash, rebase, cherry-pick or
blame.
