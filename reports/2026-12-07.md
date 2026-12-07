# Upstream review 2026-12-07

This review covers upstream `ef0cde9f..f607a44d`. It starts from the last report's `last_reviewed_upstream`, which is later than the ledger's reviewed-through `13f3bd0f`. The fork has no commits since 2026-11-12, so the fork side has not moved since the last report. The range has 18 PRs (48 commits, 9 of them merges). `git cherry` finds none of them already in the fork, and none is in the ledger. Verdicts: 4 take, 9 maybe, 6 skip. #585 is split: one commit is in Take, the rest in Skip. The most important item is #578: on Linux and macOS every link, image or file slk opens leaves a zombie `xdg-open`/`open` process until slk exits, because `launchOS` calls `cmd.Start()` and never `Wait()`. The fix is 8 lines and cherry-picks cleanly.

## Take

- **[#578](https://github.com/gammons/slk/pull/578): reap external opener processes** (`8c967827`)
  - What: `launchOS` (`cmd/slk/launch.go`) starts the opener, then calls `cmd.Wait()` in a goroutine.
  - Why: the fork has the bug. Each `o`, image preview or `[File]` open leaves a defunct child for the whole session.
  - Conflict: none.
  - Cherry-pick: clean; builds. No test; none is needed for a reap.

- **[#570](https://github.com/gammons/slk/pull/570): search mentions by name and handle, and keep the picker current** (`56ab3e78`)
  - What: `(*App).publishMentionUsers` hands both composers a fresh candidate list whenever the name map changes, including on every late `UserResolvedMsg`. Each entry also carries the Slack handle, from a new `(*cache.DB).UserIDHandles` sent on `WorkspaceReadyMsg`/`WorkspaceSwitchedMsg`.
  - Why: the fork has the bug. `SetUserNames` (`internal/ui/app.go:3389`) builds the `@` list once, and the `UserResolvedMsg` arm never updates `compose.SetUsers`. So an author whose name resolves after the workspace snapshot shows in the pane but cannot be `@`-mentioned until a workspace switch. Matching by handle is a smaller gain, but it comes with the same list. The handle query spans every workspace for Grid's sake; on a non-Grid setup that is harmless.
  - Conflict: medium (`AGENTS.md`, `cmd/slk/main.go`, `internal/ui/app.go`, `internal/ui/msgs.go`).
  - Cherry-pick: conflicts in those four files. AGENTS.md fit:
    - `SetUsers` drops the fork's `mentionList` through `mentionDataChanged` and bumps `mentionGen`. Publishing on every `UserResolvedMsg` therefore rebuilds the sorted list and invalidates the draft preview's cache each time. Check that a burst of resolutions does not make typing slow, or publish only when a name actually changed.
    - Add the table row.

- **[#576](https://github.com/gammons/slk/pull/576): render table blocks in place and keep the text after them** (`918051ae`)
  - What:
    - Adds `blocks.TableBlock`, parsed from slack-go's `*slack.TableBlock` (present in the fork's v0.23.0), with cells as plain text and per-column alignment.
    - Tables are drawn as a code block through a new `Context.RenderCode`.
    - The body takes only the leading run of rich_text and table blocks (`blockkit.BodyBlocks`). Any later rich_text or table is drawn in place through `Context.RenderBody`, so the blocks keep their order. `MessageLinks` follows the same split.
  - Why: today the fork draws a table block as the unsupported marker (`render.go:98`). Slack produces table blocks from any `markdown` block that contains a Markdown table, which is common from AI and reporting apps. The block-order fix also stops rich_text after a section from being pulled above it. This is a correctness fix for content that apps send now, but it is large: about 1,150 lines, roughly half of them tests.
  - Conflict: high, in the renderer the fork has reworked:
    - `internal/ui/messages/render.go`
    - `render_message.go`
    - `blockkit/render.go`
    - AGENTS.md
  - Cherry-pick: conflicts in those four files. `renderCodeBlock` is extracted from the code-fence path that the fork's tab-indented code fix (`aad09fb3`) also touched. AGENTS.md fit:
    - `TableToText`, `RichTextToPlain` and `BodyBlocks` are pure; add rapid properties, not only examples. For example: every cell's text appears in the output, every line is exactly `width` wide, and every block is drawn exactly once whatever the block order.
    - `RendersBody` must still agree with `appendBlock` (the comment at `render.go:45` asks for that).
    - Keep the fork's `MessageLinks` attachment scan from #336.

- **[#585](https://github.com/gammons/slk/pull/585): `c3176961` only: cancel an in-flight DM open when the new-message picker opens**
  - What: `EnterNewMessageMsg` sets `newMessageCancelled` and calls `abandonMsgPrefill()` when `openingConversation()` is true.
  - Why: in the fork, `/msg @x` followed quickly by Ctrl+N lets the `/msg` reply close the picker and leaves `ModeNewMessage` with no picker drawn. The rest of the PR is in Skip.
  - Conflict: low.
  - Cherry-pick: `reducer_new_message.go` applies cleanly and builds. Its test is in `internal_links_test.go`, which the fork does not have, and it is driven by `DMLinkURL`. Rewrite it over `msgSlashApp(t)`: run `/msg`, send `EnterNewMessageMsg`, then deliver the late `NewMessageOpenedMsg`, with no waits.

## Maybe

- **[#566](https://github.com/gammons/slk/pull/566): refresh stale user and bot identities** (`9ae12fb0`)
  - What: adds `[cache] identity_ttl_days` (default 7). `users.updated_at` is stamped on upsert. A cached user or bot past the TTL is refetched on next sight (`userResolver.CheckFresh`, memoized in `freshUntil`). `avatar.Cache` gains per-user current-URL tracking and `Refresh`, so a new avatar replaces the old one.
  - Judgement: renames and new avatars never show in the fork today, which is a real staleness bug. It costs about 725 lines, a new config key, background `users.info` traffic and a substantial rework of `avatar.Cache`. It also builds on #533's `botInfo`/`BotAuthorID`, which the fork has not taken yet (the last report's Take). Take #533 first if you want this.
  - Conflict: high:
    - `cmd/slk/user_resolver.go`
    - `users.go`
    - `history.go`
    - `rtm_handler.go`
    - `internal/avatar/avatar.go`
    - `internal/cache/users.go`
    - config
  - AGENTS.md fit: `identityFresh` with an injected `now` is good. Check its tests for real-time waits before taking it.

- **[#572](https://github.com/gammons/slk/pull/572): render and open slack:// deep links** (`c761cb66`)
  - What: `slackurl.ParseDeepLink`/`DecodeDeepLink` handle `<slack://user?team=…&amp;id=U…|@Name>` and `slack://channel?…`.
    - The renderer draws the label as a mention.
    - `o` offers the target.
    - Plain-text paths keep the label.
    - `slack://user` opens the profile dialog.
  - Judgement: the read side is a real bug, since Jira and incident bots currently show raw `<slack://…>` tokens in the fork. Opening the profile dialog from a link is extra surface. The recommendation is to take the rendering and flatten parts (about 300 lines) and leave the profile routing. That routing is also what #585's `@mention` picker builds on.
  - Conflict: medium:
    - `internal/ui/app.go`
    - `internal_links.go`
    - `messages/render.go`
    - `messages/links.go`
    - `messages/flatten.go`
    - `slackfmt`
    - AGENTS.md
  - AGENTS.md fit: `DecodeDeepLink` is a string transform, so add a Fuzz target.

- **[#568](https://github.com/gammons/slk/pull/568): `/` filters the channel list when the sidebar has focus** (`1c7419cf`)
  - What: a new `ModeSidebarFilter` (`mode_sidebar_filter.go`) filters the sidebar's rows in place.
  - Judgement: this overlaps with Ctrl+K's channel finder. Decide whether `/` should mean something different with the sidebar focused; in the fork it is message search everywhere.
  - Conflict: medium (`sidebar/model.go`, `view_sidebar.go`, `mode.go`, `keys.go`; the fork's Unreads section and narrow layout live in the sidebar).

- **[#567](https://github.com/gammons/slk/pull/567): filter the link and file lists with `/`** (`7d29c992`)
  - What: the `o`/file picker gets a `/` filter line.
  - Judgement: useful on messages with many links, but small in practice.
  - Conflict: high. It targets `internal/bubbles/linkpicker`, the move the fork declined (#434). It would have to be redone in `internal/ui/linkpicker`, and the goldens change.

- **[#584](https://github.com/gammons/slk/pull/584): `B` opens the selected message in the browser** (`851eb270`, `510ca4fd`)
  - What: `B` fetches the permalink (`selectedPermalink`, shared with `Y`) and hands it straight to the browser. The interactive hint becomes "B to open in Slack".
  - Judgement: a way out for Block Kit selects, date pickers and overflow menus that slk cannot act on. It is a small new key, about 300 lines with tests. Check that `B` is free in the fork's keymap and grouped help.
  - Conflict: low-medium (`app.go`, `content_pane.go`, `messages/ephemeral.go` `InteractiveHint`).

- **[#573](https://github.com/gammons/slk/pull/573): `K` on a sidebar row shows profile or channel info** (`13dd2bf4`, `3a1ebf86`, `0dc5e672`, `794befb9`)
  - What:
    - With the sidebar focused, `K` opens the profile dialog for a DM.
    - For a channel or group DM, it opens a confirm-prompt "info" box (type, members, created, topic, purpose), fetched through a new `ChannelService.Info`.
  - Judgement: nice to have. It adds a port method and a `conversations.info` call for each use.
  - Conflict: low-medium (`app.go`, `core/ports.go`, `bubbles/confirmprompt/view.go`).

- **[#591](https://github.com/gammons/slk/pull/591): complete `in:`/`from:`/`to:`/`with:` values in Ctrl+F search** (`bac113d6`, `841750c1`)
  - What: `searchresults.Model` suggests channel and user names after a modifier. Esc hides the suggestions first.
  - Judgement: useful if you use server search modifiers. It is about 390 lines.
  - Conflict: low (`searchresults/model.go`, `mode_workspace_search.go`, `reducer_modal_click.go`).
  - AGENTS.md fit: the value matching should use `text.Fold` and `text.Typed`.

- **[#588](https://github.com/gammons/slk/pull/588): vi normal mode in the composer (`[compose] vim_mode`)** (`30a57d4f`..`0787e900`)
  - What: a new `internal/ui/vimedit` package (about 1,350 lines of motions and operators) and a compose-normal mode, opt-in.
  - Judgement: about 2,400 lines of new surface for an opt-in editor mode. The review commits already fixed a crash, which suggests more edge cases. The fork's composer keys (ctrl+e, ctrl+x, ctrl+u) and the external editor already cover long edits. Lean decline unless you want vi keys in the box.
  - Conflict: medium (compose, the mode table, keys, help overlay).
  - AGENTS.md fit: the motions are pure functions and need rapid properties.

- **[#575](https://github.com/gammons/slk/pull/575): sort channels by recency, following Slack's `channel_sort` pref** (`95f3e552`)
  - What: reads the `channel_sort` pref from boot. When it is "recent", the sidebar sorts channels by last activity. Adds a config override.
  - Judgement: unlike the declined #354, this follows Slack's own setting instead of replacing it. Take it only if your Slack is set to recency sorting.
  - Conflict: medium (`sidebar/model.go` `sortFilteredIdx`, `internal/slack/boot`, config, goldens).

## Skip

- **[#571](https://github.com/gammons/slk/pull/571): name group DMs by display name across workspaces** (`9235d53c`): only matters on Enterprise Grid, where a user's row is cached under another workspace. Declined for the same reason as #444 and #416.
- **[#581](https://github.com/gammons/slk/pull/581): custom emoji reactions as sixel images** (`f6dab0b0`): depends on upstream's inline-sixel emoji pipeline (#523, `resolveInlineEmojiSixel`), which the fork does not have.
- **[#574](https://github.com/gammons/slk/pull/574): Drafts in the Switch Channel picker** (`5c189147`): the fork has no Drafts view.
- **[#583](https://github.com/gammons/slk/pull/583): wrap thread and draft previews onto multiple lines** (`ecc31d67`..`0d756fad`): about 1,700 lines built on upstream's `draftsview` and a new `cardlist`. This is a product change to the Threads cards, not a fix.
- **[#585](https://github.com/gammons/slk/pull/585), rest: `@user` mentions in the `o` picker open the DM** (`63b16930`, `d2756ad7`, `a0ad8147`): needs #572's `slack://` link routing. Reconsider it after #572 if that is taken.
- **[#590](https://github.com/gammons/slk/pull/590): Matrix backend (`slk --matrix`)** (`3df233af`..`b393c1b5`): about 7,600 lines and new dependencies (gomuks, zerolog) for a second chat engine.
