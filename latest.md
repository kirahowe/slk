# Upstream review 2026-12-14

This review covers upstream `f607a44d..a1882b6d`. It starts from the last report's `last_reviewed_upstream`, which is later than the ledger's reviewed-through `13f3bd0f`. The fork has no commits since the last report. The range holds 12 units: 10 merged PRs plus two direct commits (#605, #610), 32 commits in all. `git cherry` finds none of them already in the fork, and none is in the ledger. #597 and #610 are treated as one unit: #610 drops the index that #597 made redundant. Verdicts: 5 take, 3 maybe, 3 skip. The most important item is #592. With a large cache, a burst of concurrent SQLite readers can stall the UI in lock contention inside the pure-Go driver, and nothing in the fork bounds that pool. The fix is small, cherry-picks cleanly, and pairs naturally with #597/#610's thread index (23 s to 31 ms for `ListSubscribedThreads` on a 1 GB cache).

## Take

- **[#592](https://github.com/gammons/slk/pull/592): cap the SQLite pool at 5 and truncate the WAL after checkpoints** (`a3e91729`, `d514dfda`)
  - What: `cache.New` sets `SetMaxOpenConns(5)` for disk databases (`:memory:` stays at 1) and adds `journal_size_limit(64 MiB)` to `dsnPragmas`.
  - Why: the fork has the same unbounded pool (`internal/cache/db.go:37`, `:61`). The upstream profile shows nine threads spinning on modernc.org/libc's process-wide mutex under `walFindFrame` until the UI froze, and a 172 MB `-wal` file left beside a 50 MB database. SQLite already serialises writers, so the cap only queues readers.
  - Conflict: none.
  - Cherry-pick: clean.
  - AGENTS.md fit: the tests have no waits. The comments say "Five matches internal/matrix/db.go"; the fork has no Matrix engine, so drop that reference.

- **[#597](https://github.com/gammons/slk/pull/597) + [#610](https://github.com/gammons/slk/commit/a1882b6d): index messages by (channel_id, thread_ts, is_deleted, ts) and drop the old thread index** (`9bb37063`, `a1882b6d`)
  - What: #597 adds `idx_messages_thread_ts` and hoists the `ListSubscribedThreads` query into `listSubscribedThreadsSQL`, so a test can check with `EXPLAIN QUERY PLAN` that all three per-thread subqueries use the index. #610 removes `idx_messages_thread (thread_ts, channel_id)`, which the new index makes redundant, and runs `DROP INDEX IF EXISTS` after the schema block.
  - Why: the fork runs the same query (`internal/cache/threads.go:34`) with only `idx_messages_channel` to reach the rows, which means a full channel walk per subscribed thread. Upstream measured 23 s of CPU per call at 1,000 subscriptions on a 1 GB cache, cut to 31 ms. Take both together: one index fewer to maintain on every insert.
  - Conflict: low (`internal/cache/db_test.go`).
  - Cherry-pick: #597 clean. #610 on top conflicts only in `db_test.go`, where its two schema tests append to a file that differs at the end. Keep both sides.
  - AGENTS.md fit: the query-plan test is a good check. The migration tests open the database twice and need no waits.

- **[#595](https://github.com/gammons/slk/pull/595): keep whole characters in workspace initials** (`689bb3ed`)
  - What: `WorkspaceInitials` slices by runes instead of bytes. Upstream's rail tile also drops its padding when the initials are wider than two columns.
  - Why: the fork has the byte-slicing bug (`internal/ui/workspace/model.go:228`). A Japanese, Korean or Cyrillic workspace name shows U+FFFD in the rail and the window title.
  - Conflict: medium (`internal/ui/workspace/model.go`). The fork's rail `View` differs from upstream's: it has no marker slots and appends a presence dot after the initials. Take the `WorkspaceInitials` hunk as is, and redo the width guard against the fork's tile (`model.go:174-193`). Check that `日本` plus the dot still fits the rail without wrapping, since a wrap would break `ClickAt`'s row math.
  - Cherry-pick: conflicts in `model.go`. The test file applies.
  - AGENTS.md fit:
    - `WorkspaceInitials` is pure, so give it a rapid property over `proptest.PlainText`: the result is valid UTF-8, has at most two grapheme clusters, and is never empty.
    - Runes still split a ZWJ or flag emoji (`👩‍💻 Team` gives a lone `👩`). Segmenting by grapheme with the existing `entrylist` helpers is the fork's rule. Gate the emoji's width as the #301 rows say.

- **[#596](https://github.com/gammons/slk/pull/596): ctrl+y opens the theme picker on the applied theme** (`bf25fbd4`)
  - What: adds `themeswitcher.Model.Highlight(name)` (case-insensitive, and it leaves the selection alone for an unknown name). ctrl+y calls it with `styles.CurrentTheme()`.
  - Why: today ctrl+y opens on the first row, so Enter at once switches to whichever theme sorts first. This is a three-line fix with an obvious payoff.
  - Conflict: low (`internal/ui/mode_normal.go`, import and context only; the ctrl+y arm is at `:277` in the fork).
  - Cherry-pick: conflicts in `mode_normal.go` only, and the fix is a one-line hand merge. The `themeswitcher` hunk and both tests apply.

- **[#605](https://github.com/gammons/slk/commit/c7de5003): say in the help that uppercase marks persist** (`c7de5003`)
  - What: the `m` binding's help text becomes "set mark (A-Z persist; sidebar: conversation)".
  - Why: the fork has the same two tiers (`internal/ui/marks.go:28`: A-Z always persist), and the `?` overlay does not say so.
  - Conflict: low (`internal/ui/keys.go:131`). The fork's text is "set mark" and its help overlay is grouped.
  - Cherry-pick: conflicts. Make it a hand edit, for example "set mark (A-Z persist)". If `persist_all` is on, lowercase marks persist too, so the wording should not suggest that they never do.

## Maybe

- **[#562](https://github.com/gammons/slk/pull/562): keep cached history when Slack serves none** (`8e623b0c`)
  - What: when `conversations.history` returns an empty success but the cache has rows for the channel, `fetchChannelMessages` returns nil (keep the cache) and stamps `SetChannelSyncedAt`, so the channel is not refetched on every reopen.
  - Judgement: this only matters on a workspace whose plan hides old history (free plan, 90 days). There, the fork today shows the cached messages for a moment and then blanks them. The trade-off upstream names: a channel whose every message really was deleted on Slack keeps its cached rows. Take it if any of your workspaces are on a free plan; otherwise it buys nothing.
  - Conflict: low (`cmd/slk/history.go`, the code applies; `AGENTS.md` and `cmd/slk/history_test.go` conflict on context only).
  - Cherry-pick: conflicts in `AGENTS.md` and `history_test.go`. The code is unchanged in the fork's `fetchChannelMessages` (`history.go:475` contract comment). AGENTS.md fit: the AGENTS row should go in the fork's table in its own wording. The new tests use no waits.

- **[#579](https://github.com/gammons/slk/pull/579): copy message text, not image cells** (`2ad1face`)
  - What:
    - Mouse-selection copy starts at the entry's content column, skipping the avatar gutter (except on a narrow pane's continuation rows).
    - Kitty placeholder cells (U+10EEEE plus diacritics) are blanked from the plain mirror.
    - Emoji images are copied as `:shortcode:` or their glyph, through `entrylist.ImageTextSpan`, which `WrapRows` fills.
  - Judgement: the fork has the bug. `entrylist.PlainLines` only strips ANSI, so a drag-copy over a row with an avatar or an image emoji pastes private-use characters and five leading spaces per line. But the patch is about 900 lines across 19 files and is built on upstream code the fork does not have: `internal/image/placeholders.go`, `internal/ui/messages/inline_sixel.go` and changes to `emoji/place.go`. It would be a port, not a pick. One option is to port the gutter skip and placeholder blanking first (the bulk of the junk) and leave the `:shortcode:` substitution for later.
  - Conflict: high (`AGENTS.md`, `internal/emoji/place.go`, `internal/ui/messages/{model,render,render_message,wrap_rows}.go` and their tests; two files absent in the fork).
  - Cherry-pick: conflicts in 11 files.
  - AGENTS.md fit:
    - `selectedRowText` and the blankers are pure, so they need properties. For example: the copy of a row never contains U+10EEEE, and it equals the plain text with image spans substituted.
    - `entrylist`'s new `ContentCol` / `ImageText` fields belong in the entrylist row of the shared-code table.

- **[#598](https://github.com/gammons/slk/pull/598): `>` quotes the selected message into the composer** (`91e7631b`..`a39c5174`)
  - What: `>` in normal mode takes the selected message's `messages.EditSource` (falling back to a forward's shared text, then `MessageCopyText`), runs `MentionsForEdit`, and prefixes "> " to every line outside code fences (found the way the send parser finds them). It puts the result above the draft and enters insert mode. It refuses during an upload, past the composer's limit (new `compose.Model.Fits`), and when the composer is disabled.
  - Judgement: a small new key, about 75 lines of code. It is well built on helpers the fork already has (`EditSource`, `mentionsForEdit`, `beginInsertMode`). Decide whether you want quote-reply, and whether `>` is the key for it (it is free in the fork's keymap).
  - Conflict: medium (`internal/ui/keys.go`, `mode_normal.go`, `AGENTS.md`). The fork has no `app_home.go` and no `composeDisabled` or `vim.Reset` (#317 and #588 not taken), so drop those hunks and the `composeDisabled` guard.
  - Cherry-pick: conflicts in `AGENTS.md`, `keys.go` and `mode_normal.go`. AGENTS.md fit:
    - `quoteLines` is a pure string transform: add a rapid property over `proptest.ComposerText` that `mrkdwn.Convert(quoteLines(s))` puts every non-fence line in a quote and leaves fenced code byte-identical.
    - A system notice or a placeholder should probably be refused through `noticeGuard` / `sendingGuard`, like the other message actions.
    - Add the key to the grouped help overlay.

## Skip

- **[#602](https://github.com/gammons/slk/pull/602): Windows on Arm Slack desktop config path** (`f39c4056`, `c8f5e009`): Windows only, like the declined #443.
- **[#603](https://github.com/gammons/slk/pull/603): Windows Arm in the goreleaser matrix** (`18476f6a`): upstream's release config.
- **[#607](https://github.com/gammons/slk/pull/607): `core.Services` bundle for the Matrix engine** (`016027dd`, `6581bc71`): only serves upstream's Matrix backend (#590, skipped last week).
