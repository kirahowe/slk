# Upstream review 2026-11-30

This review covers upstream `81dcdb05..ef0cde9f`. It starts from the last report's `last_reviewed_upstream`, which is later than the ledger's reviewed-through `13f3bd0f`. The ledger has not yet been updated with the 2026-11-16 and 2026-11-23 reports, so the PRs in those reports are not repeated here. The range has 53 PRs (142 non-merge commits). `git cherry` finds none of them already in the fork, and none is in the ledger. Verdicts: 14 take, 26 maybe, 13 skip. Several of the takes are partial: only one commit, or one part of a larger PR.

The most important item is #467's bounded image decode. The fork's `internal/image/fetcher.go` calls `image.Decode` with no pixel limit (line 281) and `io.ReadAll` on the response body with no size cap (line 470). Anyone who can post an image or a link-preview image can send a PNG of a few KB that declares a huge canvas. The allocation then fails and kills slk, and Go cannot recover from that. The fix is about 40 lines to port by hand, without the rest of the PR.

The next most useful takes:
- #533: every sender of one incoming webhook shows the first sender's name.
- #476: a dropped file path with spaces is pasted as text instead of attached.
- #509's `c09bc06b`: VS16 emoji rows are drawn a column off on kitty.
- #545: Threads and Activity can both be lit in the sidebar at once.

## Take

- **[#467](https://github.com/gammons/slk/pull/467): image validation, the bounded decode only** (merge `7c91e9d1`; the code is in `8abe4575`)
  - What: `internal/image/fetcher.go` gets a `safeDecode` that:
    - reads `image.DecodeConfig` first;
    - refuses any image that declares more than 25 MP (`maxImagePixels`);
    - turns a decoder panic into an error.

    `tryDownload` also stops reading a body at 32 MB (`io.LimitReader`, `maxImageBytes`).
  - Why: this is a remote crash in the fork today. Every image decode goes through `fetchInner`'s unbounded `image.Decode(file)`. Leave out the rest of the PR, which is about 1,900 lines: the `image_loading` setting (trusted/confirm/off), `trusted_image_hosts`, an `I` key to allow held-back images, and a redirect guard. That part is a privacy feature, since preview images can act as tracking pixels. It is large surface for this fork; consider it separately only if the privacy matters to you.
  - Conflict: low for the bound itself (`fetcher.go`). The full merge also conflicts in config, `app.go`, imgrender, `keys.go`, `reducer_io.go`, AGENTS.md and the wiki.
  - Cherry-pick: the full merge conflicts in the files above. Port by hand: `safeDecode`, the two constants and the `LimitReader`, plus `TestSafeDecodeRefusesHugeDimensions` and `TestFetcherRefusesOversizedBody`. The PR's `fetcher.go`/`policy.go` diff applied on its own builds and passes the image tests. Do not take the `Gated`/`LoadPolicy` code.

- **[#533](https://github.com/gammons/slk/pull/533): webhook sender identity** (`8701ac6a`, `f47eace1`; merge `14853433`)
  - What: a bot message with no user is keyed on `core.BotAuthorID(botID, username)` (`B123/name`) instead of the bare bot_id. This applies in `messageAuthor` (`cmd/slk/users.go`), `rtmEventHandler.messageAuthor`, `enrichCachedRow` and `userResolver.RequestBot`. Old cached rows keyed by bare bot_id are re-keyed from raw_json (`isBareBotID`). Avatar keys are path-escaped (`avatar.avatarKey`). One bot's senders share a single `bots.info` request through `singleflight` and a `botInfo` map.
  - Why: the fork has the bug. `cmd/slk/users.go` returns `m.BotID`, so every sender of one webhook (alerting, CI, integrations posting under different usernames) shows the first sender's name and avatar once bots.info resolves.
  - Conflict: low:
    - `cmd/slk/history.go` and `internal/avatar/avatar.go` conflict only on neighbouring upstream-only code (huddle rooms, sixel avatars).
    - `internal/core/suppress.go` and its test are modify/delete conflicts; drop them, since the fork has no suppression.
    - AGENTS.md.
  - Cherry-pick: conflicts in `cmd/slk/history.go`, `internal/avatar/avatar.go`, `internal/core/suppress.go` and `suppress_test.go`. With those resolved (keep the fork's side, add `isBareBotID`, delete the suppress files, add the `internal/core` import), it builds, vets, and the `cmd/slk`, `internal/avatar` and `internal/core` tests pass. AGENTS.md fit:
    - `BotAuthorID`/`AuthorBotID` are pure and need a rapid round-trip property, including usernames that contain `/`.
    - `isMissing`/`markMissing` stays keyed by botID, which is correct.
    - Add the table row.

- **[#476](https://github.com/gammons/slk/pull/476): attach a pasted file path the terminal quoted or escaped** (`782235d7`, `cf0a6b27`; merge `660ac38e`)
  - What: `resolveFilePath` becomes `filePathCandidates(text)`. It returns the literal path first, then versions with `My\ File.pdf`, `'…'`, `"…"` or `file://` undone (`unshellPath`, `unshellPathSep`, `unescapeBackslashes`). `tryAttachFromClipboard` attaches the first candidate that is a regular file.
  - Why: the bug is real in the fork. `internal/ui/app.go`'s `resolveFilePath` does no unquoting, so a file dropped from Ghostty or iTerm2 whose name contains a space is pasted as text. Trying the literal path first keeps names that really contain a backslash working.
  - Conflict: low (the AGENTS.md row only).
  - Cherry-pick: conflicts in AGENTS.md only. `app.go` and `paste_path_test.go` apply cleanly, and it builds and passes its tests. AGENTS.md fit: `unshellPathSep`/`unescapeBackslashes` are pure string transforms with only example tests, so add a rapid property or Fuzz target. For example: escape or single-quote any path and the transform returns the path. Keep upstream's table row.

- **[#509](https://github.com/gammons/slk/pull/509): declare grapheme widths to the renderer** (`c09bc06b` only; merge `4e1bc95e`)
  - What: `declareGraphemeWidths` returns `tea.ModeReportMsg{Mode: ansi.ModeUnicodeCore, Value: ansi.ModeSet}` from `App.Init`. bubbletea v2.0.6 then measures cells with grapheme widths, the same as lipgloss.
  - Why: bubbletea measures with wcwidth until the terminal answers the DECRPM 2027 query, and kitty, among others, never answers. On a row with a VS16 emoji (for example U+1F5D3 U+FE0F) the renderer is then a column off: partial updates leave stale cells and draw over pane borders. The fork's #301 gate covers only the sidebar, overlays and pickers; message bodies still contain VS16 pairs. About 20 lines. Do not take the other commit, `e9da34d1` (Grid routing for the app Home feature).
  - Conflict: low (`internal/ui/app.go`, AGENTS.md).
  - Cherry-pick: conflicts (`AGENTS.md`, `internal/ui/app.go`). Resolved by hand in a trial: add it to both `Init` branches, as `tea.Batch(declareGraphemeWidths, a.loadEmojiHistory())`. With that, it builds and `go test ./internal/ui` passes. The test has no waits. Put the AGENTS.md row next to `emoji.Width`.

- **[#545](https://github.com/gammons/slk/pull/545): keep exactly one destination lit, follow pane focus** (`c864bc8b`)
  - What:
    - The sidebar's `threadsActive`/`draftsActive`/`activityActive` bools become one `activeView` field; `ClearActiveView()` hands the marker back to the channel, and `isActiveRow` is the one check `View()` makes.
    - `retargetActiveChannel` calls `sidebar.SetActiveChannelID`, so `focusWindow` moves the marker.
    - When the sidebar is unfocused, its cursor row draws as active.
  - Why: both bugs are confirmed in the fork:
    - Open Threads, then press Ctrl+A, and both synthetic rows show ▌ (`reduceActivity` never clears `threadsActive`).
    - With split windows, the marker stays on the old channel after a focus change.
  - Conflict: high, but from fork drift rather than real disagreement. Upstream's Drafts and App Home files come up as DU. Conflicts: `sidebar/model.go`, `reducer_activity.go`, `reducer_channels.go`, `reducer_links.go`, `reducer_threads.go`, `reducer_workspace.go`, `windows.go`, `windows_test.go`, AGENTS.md.
  - Cherry-pick: conflicts (the files above). Port by hand:
    - Drop `viewDrafts`.
    - The fork's `retargetActiveChannel` returns nothing.
    - The fork already hides the channel marker while Threads or Activity is shown, so only the exclusivity, the focus-follow and the unfocused-cursor case are new.

    `TestOnlyOneDestinationIsActive` is example-only. A rapid state-machine property would fit better: after any sequence of activations, at most one row is lit.

- **[#561](https://github.com/gammons/slk/pull/561): render custom emoji in Activity cards** (`064c75d9`)
  - What: `activityview.Model` gets `SetEmojiContext`, `SetEmojiCustoms`, `HandleEmojiImageReady` and `Flushes`. `renderCard` passes the place context, the custom emoji and the flushes into `RenderSlackMarkdownOpts`, and `renderActivityViewPanel` writes the kitty uploads.
  - Why: the fork shows custom emoji in Activity cards as `:shortcode:` (`activityview/model.go:581` passes only names). The fork's `threadsview` probably has the same gap, and upstream did not fix it there.
  - Conflict: low (`activityview/model.go`, `app.go`, `reducer_io.go`, `view_messages.go`; context only).
  - Cherry-pick: conflicts in 4 files. After hand resolution it builds, vets, and the activityview and ui Activity tests pass. Writing to `imgpkg.KittyOutput` from the view matches the fork's `draft_preview.go`.

- **[#511](https://github.com/gammons/slk/pull/511): clocks follow appearance.timestamp_format** (`13e8a334` only; merge `edb3cc53`)
  - What: adds `messages.TimestampLayout()`. The profile dialog's local-time clock (`userprofile/localtime.go`), its DND "until" time (`userprofile/view.go`) and the DM header's DND suffix (`presence.go` `dmTopicLayout`) use it.
  - Why: these are hardcoded in the fork and ignore the user's setting. Note that the DM header's default changes from 24h to "3:04 PM" unless the user sets the format. Skip the sixel-avatar commits `35ac99f4` and `02b71b0f`: they need #495's `sixelAvatarFn`.
  - Conflict: low (`internal/ui/presence.go`).
  - Cherry-pick: conflicts in `presence.go`. Keep the fork's file, swap `dmTopicLayout` for `messages.TimestampLayout()`, add the import and run gofmt. It then builds and the userprofile, ui and messages tests pass.

- **[#548](https://github.com/gammons/slk/pull/548): transparent sixel payloads** (second half of `f6369a4e` only)
  - What: `SixelRenderer.Render` uses DECSIXEL P2=1 so unset pixels stay transparent. A new `thresholdAlpha` hard-edges alpha after bilinear scaling.
  - Why: sixel images with transparency (PNG attachments, and Block Kit images through #362) paint a black box on foot and similar terminals. For the first half, the DECRQM 2027 probe, see Maybe.
  - Conflict: low (`internal/image/sixel.go`, which only sits next to #504's `SixelPixelSize`).
  - Cherry-pick: `sixel.go` and `sixel_alpha_test.go` conflict on adjacency only. With `SixelPixelSize` dropped it builds and the image tests pass. AGENTS.md: `thresholdAlpha` is pure and needs a rapid property: alpha ends up 0 or 255, and opaque pixels are unchanged.

- **[#506](https://github.com/gammons/slk/pull/506): keep the compose cursor after tab completion** (`3d9e55d2`; merge `a19896f5`)
  - What: `compose.(*Model).setInputCursor(byteOffset)` puts the cursor right after the inserted text in `insertMention`, `insertChannel` and `insertEmoji`, on the right line of a multi-line or wrapped draft.
  - Why: in the fork, completing `@name` mid-draft moves the cursor to the end (`compose/model.go` calls only `SetValue`).
  - Conflict: none (`internal/ui/compose/model.go`).
  - Cherry-pick: clean. Change the test's import from `internal/bubbles/channelpicker` to `internal/ui/channelpicker`, and `go test ./internal/ui/compose` passes. A rapid property fits AGENTS.md: for any draft and insertion point, the cursor ends at `len(before)+len(inserted)`.

- **[#546](https://github.com/gammons/slk/pull/546): show the selection over a thread parent with no replies** (`a7776437`)
  - What: the no-replies early return in `thread.Model.viewInternal` passes `applySelection` to `m.list.Compose` instead of `false`.
  - Why: in the fork, dragging over a reply-less parent copies on release but draws no highlight. Upstream's `TestNoRepliesViewShowsSelection` fails on the fork and passes with the fix.
  - Conflict: low (`internal/ui/thread/model.go`; the surrounding lines carry #495's `PlaceSixel`).
  - Cherry-pick: conflicts in `thread/model.go`. Apply the one-word change by hand and add the test file; `go test ./internal/ui/thread` passes.

- **[#543](https://github.com/gammons/slk/pull/543): keep the reply cache when a refetch returns the same replies** (`79e8bc7a`)
  - What: `thread.Model.SetThread` keeps the rendered reply cache when all of these hold:
    - it is the same conversation;
    - reaction nav is off;
    - `reflect.DeepEqual(replies, m.replies)`.

    Only the layout and chrome are invalidated.
  - Why: the fork opens threads the same way, from cache and then a fetch (`cachedThreadRepliesCmd`, then `paneRows`). The fetch usually returns identical rows, and re-rendering a long thread for them costs hundreds of ms. The unread boundary is computed at layout level, so it still updates. Measure on a long thread before committing.
  - Conflict: low (`internal/ui/thread/model.go`, `model_test.go`). Drop upstream's `messages.Visible(m.hide, …)` line, which the fork doesn't have.
  - Cherry-pick: conflicts in both files. A hand port (about 10 lines plus the test) passes `go test ./internal/ui/thread ./internal/ui`.

- **[#522](https://github.com/gammons/slk/pull/522): paste into the composer on middle click** (`81a5095d`; merge `15978e57`)
  - What: `reduceMouse` sends `tea.MouseMiddle` to `reduceMiddleClick`. A middle click on a compose region enters insert mode there (`beginInsertMode`) and runs `smartPaste`. It is refused under a modal, during bootstrap, during an upload, and in a split window.
  - Why: slk turns on mouse reporting, and `reduceMouseClick` returns early on any button but left (`reducer_mouse.go:179`). So the terminal's middle-click paste is swallowed today. It pairs with copy-on-drag. About 65 lines.
  - Conflict: low (`internal/ui/reducer_mouse.go` auto-merges).
  - Cherry-pick: merges cleanly but does not build. It refers to `a.composeDisabled`/`composeBlockedText()` from the declined #317. Delete that guard and `TestMiddleClickRefusedChannelLeavesThreadDraftAlone`; then it builds and the other 8 tests pass. AGENTS.md fit: add a guard so that in insert mode, an edit included, a middle click into the other pane's composer cannot switch composers. The click-focus rule goes through `clickFocus`. `smartPaste` reads the clipboard, not X11 PRIMARY; say so in the commit.

- **[#555](https://github.com/gammons/slk/pull/555): reaction picker Ctrl+N/Ctrl+P** (`51fccca7`)
  - What: `reactionpicker.HandleKey` accepts `ctrl+n`/`ctrl+p` alongside down/up.
  - Why: every other picker in the fork already does this; the reaction picker is the odd one out.
  - Conflict: none in code (`wiki/Keybindings.md`).
  - Cherry-pick: conflicts in `wiki/Keybindings.md`. The source applies and the tests pass. The test hunk needs re-adding by hand at the end of `mode_reaction_picker_test.go`. It uses `newTestApp`, `pressKey` and `highlightedEmoji`, which the fork has.

- **[#565](https://github.com/gammons/slk/pull/565): SLK_MENTIONS for status_command** (`8f216cc3`)
  - What: `sidebar.Model.MentionTotal()` sums `MentionBadge`. `notifyReadStateChanged` passes it through `DesktopService.ReportStatus`, which gains a `mentions` argument, to `StatusReporter`, which exports `$SLK_MENTIONS`.
  - Why: about 30 additive lines. A status-bar script can then tell "mentioned" apart from "unread".
  - Conflict: low to medium (`internal/notify/status.go` around the fork's `beforeRun`/`afterRun`, `status_test.go`, `sidebar/model.go`, AGENTS.md; two upstream-only tests come up DU).
  - Cherry-pick: conflicts (the files above). All of it is mechanical:
    - Drop the `hidesPeer` filter (#426 was declined).
    - Update the fork's other `ReportStatus` fakes.
    - Add a rapid property for `MentionTotal`: it equals the sum of the badges, and is 0 with no read-state reader.

## Maybe

- **[#516](https://github.com/gammons/slk/pull/516): press Block Kit buttons on regular messages (click or b)** (`ef0cde9f`)
  - What: `b` also opens the action dialog for Block Kit buttons on ordinary messages; with buttons under several cards, it asks for the card first. A click on a drawn button presses it. The press goes to `blocks.actions` with a message container and `bot_id`. `MessageItem.BotID` is now filled for every bot message. About 860 lines.
  - Judgement: of the app series, this is the generally useful part: approval bots, polls and on-call bots stop saying "open in Slack", and it extends the fork's existing `b`/`actionPromptRef` flow. It does not stand alone. It needs `internal/slack/block_action.go` from #508 and `RenderResult.ActionHits` from #513. Port those two pieces plus this, and leave out the Home tab and the modals. A button that opens a modal would still get the fork's toast.
  - Conflict: high (`action_prompt.go`, `messages/ephemeral.go`, `render_message.go`, `reducer_mouse.go`, `thread/model.go`, `cmd/slk/main.go`, plus its prerequisites).

- **[#508](https://github.com/gammons/slk/pull/508): show an app DM's Home tab and press its buttons** (merge `8b815a78`)
  - What: opening an app conversation calls `conversations.info?return_app_home=true`. If the app has a Home tab, the messages region shows it (`ViewAppHome`, `internal/ui/apphome`), and `t` toggles between Home and Messages. `b` presses buttons through the undocumented `blocks.actions`, then re-fetches twice. New `core.AppHomeService` port. About 2,240 lines.
  - Judgement: this is the same shape as #317, which was declined (a request per app DM opened, large surface), at twice the size. Lean decline, but #516 needs its `BlockAction` client.
  - Conflict: high (`app.go`, `keys.go`, `windows.go`, help goldens, AGENTS.md). Its Grid routing calls `sameUserOrgClient`, which the fork lacks. Its `tea.Tick` must go through `tick`.

- **[#513](https://github.com/gammons/slk/pull/513): press an app Home button by clicking it** (merge `44e0a965`)
  - What: the Block Kit renderer records button positions (`RenderResult.ActionHits`), and the Home pane hit-tests clicks against them.
  - Judgement: only with #508, except that `ActionHits` is a prerequisite for #516's click path.
  - Conflict: low to medium (`blockkit/render.go`, `parse.go`, `reducer_mouse.go`).

- **[#514](https://github.com/gammons/slk/pull/514): progress dots while an app Home view reloads** (merge `b5bfe1e6`)
  - What: the status bar animates "Updating app view..." while the re-fetches after a press are in flight.
  - Judgement: cosmetic, and only with #508. Its two `tea.Tick` calls must become `tick`. Its direct `statusbar.SetToast("")` needs checking against `TestToastsGoThroughToastSetters`.
  - Conflict: low (files new with #508).

- **[#517](https://github.com/gammons/slk/pull/517): show and press app modals** (merge `0d756f27`)
  - What: parses `view_opened`/`view_updated`, adds `views.get`, and draws modals read-only in a new `ModeAppView` (`internal/ui/appview`). Buttons are pressable; a submit toasts that slk can't submit. About 2,550 lines.
  - Judgement: it replaces the fork's "opened a dialog slk can't show yet" toast with a read-only modal. That is large surface for read-only dialogs. Lean decline unless #508 is taken. It changes the `EventHandler` interface and routes through `orgOrOwnClient` (Grid). Its `tea.Tick` must go through `tick`.
  - Conflict: high (`rtm_handler.go`, `slack/events.go`, `app.go`, `mode.go`, `mode_handlers.go`, `confirm.go`, dialog goldens).

- **[#526](https://github.com/gammons/slk/pull/526): app modal input fields drawn read-only; select and copy in a modal** (merge `7b300edd`)
  - What: input blocks are drawn as read-only fields instead of `[unsupported block: input]`, and drag-select and copy work inside the modal.
  - Judgement: only with #517. The read-only input-field rendering in `blockkit` could be taken alone if `[unsupported block: input]` shows up in messages.
  - Conflict: medium (`blockkit/render.go`, `parse.go`, `drag.go`, `reducer_modal_click.go`).

- **[#519](https://github.com/gammons/slk/pull/519): slash-command popup with Tab completion** (merge `aa7f2d13`)
  - What: typing `/` in an empty composer opens a popup (`internal/bubbles/commandpicker`) listing the workspace's commands, fetched per connect via `client.appCommands`, plus the built-ins. Enter inserts the chosen command while the popup is open. `runCommand` sends `team_id` only for listed commands. About 2,150 lines.
  - Judgement: discoverability only, at the cost of rewriting the fork's heavily customised `compose/model.go` and `mode_insert.go`. Lean decline. The `team_id` change has no stated bug behind it, so do not take it alone.
  - Conflict: high (`compose/model.go`, `mode_insert.go`, `cmd/slk/workspace.go`, `sidebar/model.go`, `view_messages.go`, goldens, AGENTS.md).

- **[#512](https://github.com/gammons/slk/pull/512): clickable channel mentions** (merge `8f6960a1`)
  - What: `#channel` mentions become OSC 8 links to `slack://channel?id=…`, handled in-app by `OpenLinkMsg`, which joins the channel if needed. `ExtractLinks` returns them, so `o` offers them.
  - Judgement: only the `o` half fits the fork. In the fork the terminal opens OSC 8 links itself, so a click would hand the `slack://` URL, which carries no team, to the OS. If taken: change `ExtractLinks` and have `routeLink` handle `slack://` before the browser fallback; skip the renderer change. `ExtractLinks` is pure and needs a property over `proptest.SlackText`.
  - Conflict: medium (`app.go`, `links_test.go`, `reducer_channels.go`, `reducer_links.go`, AGENTS.md).

- **[#525](https://github.com/gammons/slk/pull/525): notify on the active channel and on subscribed threads** (merge `97dcc673`)
  - What: two `[notifications]` options, both off by default. `on_thread_reply` notifies for replies in threads with an active `thread_subscriptions` row (new `cache.DB.IsThreadSubscribed`). `on_active_channel` lifts the suppression for the channel on screen.
  - Judgement: `on_thread_reply` covers a real gap: Slack notifies for replies in threads you follow, and slk does not unless you're mentioned. It is about 80 lines and opt-in. The active-channel half is niche; take only the thread half if you like. A reply is still suppressed while its parent channel is on screen. `ShouldNotify` is pure but its tests are example-only, so add a property.
  - Conflict: low (`cmd/slk/rtm_handler.go` around `NotifyContext`/`wctx.Self`, `event_handler_test.go`, AGENTS.md).

- **[#551](https://github.com/gammons/slk/pull/551): marks for a whole DM or channel** (`018898b0`)
  - What: with the sidebar focused, `m`+letter marks the highlighted conversation; jumping opens it at the latest message. Marks gain a `channel_type` column (`addColumnIfMissing`), and `:marks` shows `@name` for DMs.
  - Judgement: a small, vim-shaped addition. It changes what `m` does with the sidebar focused: today `m` marks the channel pane's selection. About 120 lines plus a schema column. `channelLabel` is pure, so a property is cheap.
  - Conflict: low (only `AGENTS.md` and `internal/ui/set_mark.go` conflicted in a trial pick).

- **[#564](https://github.com/gammons/slk/pull/564): z/Z jump between channels with mentions** (`b415bfac`)
  - What: `z`/`Z` cycle through sidebar rows with `MentionBadge > 0`, wrapping and skipping the open one.
  - Judgement: the fork's `a`/`A` already visits the Unreads section first, and mentions sit there. So this helps only when ordinary unreads crowd the mentions. `z` is free. If taken, port it as a sibling of the pure `nextUnread`, with a rapid property, rather than taking upstream's `nextMatching`.
  - Conflict: medium (`keys.go` grouped help, `sidebar/model.go`, AGENTS.md).

- **[#493](https://github.com/gammons/slk/pull/493): star and unstar conversations** (merge `2bf31446`)
  - What:
    - `/star` and `/unstar` built-ins (`stars.add`/`remove`), with an optimistic sidebar move and a revert on refusal.
    - A `star_added`/`star_removed` socket handler.
    - `SectionStore.SetChannelStarred`.
    - A queue that holds star changes while the socket is down.
    - A clickable ☆/★ glyph in the channel header.

    About 1,000 lines of source.
  - Judgement: do you star from slk? The live star echo is the most useful part: today a star made elsewhere shows only after a re-bootstrap. The header glyph changes 51 goldens; consider leaving it out. Fork fit:
    - Upstream writes `wsCtx.Channels[i]` directly; in the fork, `stars.go` must use `publishChannels` and join the owner list for `TestOwnerSlicesStayOnTheOwnerPath`.
    - `recoverStarredConversation` blocks the event owner on a 15s network call.
    - `starWake` must merge into `PendingEventHandler`.
  - Conflict: high (`cmd/slk/main.go`, `rtm_handler.go`, `core/ports.go`, `adapters.go`, `slack/events.go`, `app.go`, `panellayout.go`, goldens; the Grid files come up DU).

- **[#534](https://github.com/gammons/slk/pull/534) and [#536](https://github.com/gammons/slk/pull/536): order DMs by recent activity** (merges `1a482bc0`, `2ca7992e`)
  - What: `[sidebar] sort_dms_by_recency`, on by default, reorders unpinned DMs within each section: unread first, then latest message (`ReadState.LatestTS`, advanced by `noteFetchedLatest`), then last read, then name. A header click toggles it. #536 also widens `GetWorkspaceReadState` to every DM row, a Grid fix.
  - Judgement: Slack orders DMs by recency; slk sorts them alphabetically. Do you want the navigation order to change by default? Port the idea, not the code. The code is built on upstream's sidebar options (#407 was declined). Instead, add a second key in the fork's pure `sortFilteredIdx`, with a rapid property. Skip the header control and the Grid query. Upstream compares timestamps as strings (`m.Timestamp > latestTS`), where AGENTS.md requires `messages.CompareTS`.
  - Conflict: high (`sidebar/model.go`, `app.go`, `cmd/slk/ui_settings.go`, `config.go`, `cmd/slk/history.go`, wiki).

- **[#507](https://github.com/gammons/slk/pull/507): per-workspace default_channel** (merge `846e2d61`)
  - What: `[workspaces.<key>] default_channel` opens a named channel at startup and on the first switch to that workspace each session, ahead of the last-visited channel. It adds `core.ChannelNameMatcher`, which `matchChannelByName` delegates to.
  - Judgement: restoring the last-visited channel already covers most of this. Lean decline unless you want a fixed landing channel. If taken, `ChannelNameMatcher` is pure and needs a property.
  - Conflict: medium (`reducer_workspace.go`, `config/workspaces_test.go`, wiki, AGENTS.md).

- **[#524](https://github.com/gammons/slk/pull/524): sync composer drafts with Slack, and a `:drafts` list** (merge `b5b39335`, 33 commits)
  - What: the composer's unsent text becomes Slack's draft for that conversation. A 2s `tea.Tick` diffs each composer slot and saves through new `drafts.create`/`update`/`delete`/`list` clients, behind `core.DraftService` and a per-workspace engine. Drafts load on connect and flush on quit, and a send passes `draft_id` to `chat.postMessage`. It also adds a `:drafts` modal, a Drafts view with a "✎ Drafts" sidebar row, and `[compose] sync_drafts`, on by default. About 2,900 lines of Go, 3,000 of tests and a 3,900-line plan.
  - Judgement: the gain is drafts that survive quitting slk (the fork's are in memory only) and that appear on other devices. The costs:
    - Large surface, the shape of #317 and #426.
    - Several `drafts.*` request shapes are uncaptured.
    - Background writes every 2s while typing.
    - The send hook would need porting onto `beginSend`/`beginReply`/`pendingOps`.

    If persistence across restarts is the real want, a local cache-backed draft store is far smaller. Lean decline. There are no standalone bug fixes inside it. If ported:
    - Its timers use `tea.Tick` and must use `tick`.
    - A test helper named `tick(t, a)` collides with the fork's `tick`.
    - `cmd/slk/drafts_test.go` has three `time.After(50ms)` quiet-period checks.
  - Conflict: high (`app.go`, `mode_insert.go`, `mode_normal.go`, `sidebar/model.go`, `compose/model.go`, `slack/client.go`, `link_chips.go`, about 25 goldens, AGENTS.md).

- **[#530](https://github.com/gammons/slk/pull/530): preserve nested Slack quotes** (`ee64cd8c`; merge `2a53b0f4`)
  - What:
    - Sending: `>>` becomes a second `rich_text_quote` with `Border: 1`.
    - Reading back: `RichTextToMrkdwn`/`RichTextToMarkdown` honour `Border`.
    - Rendering: `> > ` lines are drawn with a double bar; three or more levels are drawn as two.
  - Judgement: the fork does lose nesting. `Convert("> q\n>> nested")` gives one quote whose text is `q\n> nested`, and no code reads `Border`, so received nested quotes draw as a single bar. It is a small fidelity gain if your workspaces quote quotes. It is not a pick: upstream's `walk.go` is an older copy of the fork's converter, which has since rewritten this as `walkQuote`. A port must keep the `EditSource` round-trip properties holding with `Border`, and add a rapid case for nesting.
  - Conflict: high (`mrkdwn/walk.go`, `typedurl_test.go`, `richtext_markdown.go`, `render.go`, `render_test.go`).

- **[#528](https://github.com/gammons/slk/pull/528): open the selected message in $EDITOR** (`bfd48f1c`; merge `10b20107`)
  - What: in normal mode, the `OpenInEditor` key writes `MessageCopyText(selected)` to a temp file and opens the editor, in effect read-only. If the file is changed, a toast says to press `E`. It renames `EditorFinishedMsg` to `ComposeEditorFinishedMsg`.
  - Judgement: a niche viewer for long messages; `y`, drag-copy and `o` already exist. The fork's binding is ctrl+x, not ctrl+e, so a port would go on normal-mode ctrl+x. Lean decline.
  - Conflict: low to medium (`editor.go`, `keys.go`, `mode_normal.go`, `reducer_io.go`, help goldens).

- **[#532](https://github.com/gammons/slk/pull/532): `y` and `o` on Activity cards** (`f59afaef`; merge `1b4fb76d`)
  - What:
    1. Mouse link clicks in Activity cards.
    2. `clipToWidth` moves to `ansi.Truncate`.
    3. `y`/`o` act on the selected Activity card (`activityview.SelectedBody`).
  - Judgement: only part 3 is relevant. Part 1 is the mouse link-clicking declined with #358. Part 2 is already in the fork. In the fork, `y`/`o` silently do nothing in Activity. Do you want them there? About 40 lines. Route `o` through `messages.MessageLinks`, not `ExtractLinks(body.Text)`.
  - Conflict: medium (`app.go`, `reducer_mouse.go`, `activityview/model.go`, AGENTS.md).

- **[#535](https://github.com/gammons/slk/pull/535): keep the split-window layout still when focus moves** (merge `bf8c4b00`)
  - What: an unfocused split window draws the same bottom region as the focused one: a typing row, the spacer, and its own draft in a disabled compose box (`compose.Model.DraftView`, a second textarea). It also gets the same right gutter, so nothing jumps when focus moves.
  - Judgement: worth it only if you use split windows. The fork has the same jump (`renderUnfocusedWindow`). The cost is about 230 lines in the fork's reworked `compose/model.go`, plus golden churn.
  - Conflict: high (`compose/model.go`, `view_messages.go`, `window_split.ansi`, AGENTS.md).

- **[#542](https://github.com/gammons/slk/pull/542): show the icon a webhook message was posted under** (`875b2397`)
  - What: captures the `icons.image_*` that slack-go drops, from history/replies and socket frames, into a `botIconStore` keyed by `core.BotAuthorID`. `RequestBot` prefers that icon.
  - Judgement: the avatar half of #533, and it needs #533 first. Its HTTP capture hangs off upstream's huddle `roomTap` transport, which the fork lacks, so the tap would be new code. Take it only if per-sender avatars matter after #533. Its `put` compares ts as strings; use a numeric compare.
  - Conflict: high (`slack/client.go` around the transport, `cmd/slk/user_resolver.go`; `huddle_room.go` is absent).

- **[#556](https://github.com/gammons/slk/pull/556): set any status from Ctrl+S, pick from recent ones** (`3243c8e5`)
  - What: a "Set a status..." dialog (emoji, text, a "clear after" choice) and up to five recent statuses from the undocumented `users.customStatus.list`. About 1,730 lines across 41 files.
  - Judgement: it answers #360's decline reason (hardcoded presets), but it is built on #360, which the fork does not have. Do you want to set your Slack status from slk? If yes, port only the free-form dialog and Clear, without the presets. If ported:
    - `ClearAfter.Expiry`, `EndOfDay`/`EndOfWeek` and `TruncateLeft` are pure and need properties (use `proptest.Zone()`/`tztest`).
    - The fork has no `bubbles/ansi/truncate.go`.
  - Conflict: high (`presencemenu/model.go`, `cmd/slk/main.go`, `core/ports.go`, goldens, AGENTS.md).

- **[#548](https://github.com/gammons/slk/pull/548): grapheme-cluster glyphs under mode 2027** (first half of `f6369a4e`)
  - What: a startup DECRQM 2027 probe (`imgpkg.ProbeDECRQM`, blocking up to 200ms in raw mode). When the terminal confirms 2027, `ShouldRenderUnicode` accepts any single grapheme cluster.
  - Judgement: as written it does nothing in the fork, because no production path calls `ShouldRenderUnicode` (display goes through `emoji.TextGlyph`). Taking the idea would mean `TextGlyph` returns whole clusters (VS16, ZWJ, flags, skin tones) on 2027 terminals (foot, Ghostty, WezTerm), partly reversing #301 there. `probe_test.go` waits 50ms on a blocking reader and would need rewriting.
  - Conflict: high (`emoji/shouldrender.go`, `cmd/slk/main.go`, `image/probe.go`, AGENTS.md).

- **[#521](https://github.com/gammons/slk/pull/521): emoji by codepoint name ("1f44d")** (`31252ea9`; merge `56d439bf`)
  - What: `emoji.CodepointsFromName` parses names like `1f44d-1f3fd`, accepting only known emoji. `ShortcodeGlyph`, `Sprint`, `ResolveShortcodesInText`, `CanonicalSlackName` and `UsedInText` all use it.
  - Judgement: some clients post reactions under codepoint names, which slk shows raw. About 200 lines for a rare case; take it only if you have seen raw `1f44d` reactions. If ported:
    - `ResolveShortcodesInText` must keep the `TextGlyph` gate (#301).
    - `CodepointsFromName` needs a Fuzz target.
    - The `stale.go`/`emoji_frecency.go` parts don't exist in the fork.
  - Conflict: high (`emoji/frecency.go` and its test, AGENTS.md; several files absent).

- **[#504](https://github.com/gammons/slk/pull/504): re-measure the sixel cell size after it settles** (merge `44f13ca3`)
  - What: on sixel terminals, `watchCellPixels` re-measures the cell size on SIGWINCH and on a 3s early ticker. On a change it re-points the encoders, clears the image caches and the screen, and erases the payload's real pixel extent.
  - Judgement: fixes images drawn at 2x on foot with fractional scaling, and after a font zoom. Sixel only, so skip unless you use a sixel terminal. The fork has no `cmd/slk/cellpixels.go` (its probe is inline in `main.go`), so it would be a hand port.
  - Conflict: high (`cmd/slk/cellpixels.go` missing, `image/sixelpaint.go`, `ui/msgs.go`, AGENTS.md).

- **[#523](https://github.com/gammons/slk/pull/523): custom emoji as inline sixel images** (`f6444824`; merge `ed755bf1`)
  - What: on sixel terminals with `emoji_images = "on"`, custom emoji in message bodies become sixel rows (`emoji.InlineSixel`). It also adds `mapOutsideOsc8`, so shortcodes inside link targets are not rewritten.
  - Judgement: about 600 lines for sixel users only; kitty users already get images. It would cover the channel pane only. Decline unless you use sixel.
  - Conflict: low (`messages/render_message.go`, AGENTS.md).

- **[#547](https://github.com/gammons/slk/pull/547): click and wheel the composer emoji popup** (`74df0a38`)
  - What: a click on an emoji autocomplete row inserts it, and the wheel moves the highlight. Sixel shows previews of custom emoji.
  - Judgement: the sixel half needs #523. The mouse half is a product choice: the fork's dialogs are clickable, but #358 was declined. The popup row math would need redoing against `chrome.Popup`.
  - Conflict: high (`panellayout.go`, `reducer_mouse.go`, `view_messages.go`, `view_thread.go`).

## Skip

- **[#527](https://github.com/gammons/slk/pull/527): mrkdwn.Convert switches to Slack mrkdwn**: replaces the fork's goldmark converter with a hand-written parser (new `okneniz/parsec` dependency, a lipgloss bump), drops `**bold**` and the mrkdwn fallback, and deletes `tokens.go`/`typedurl.go`, which `compose.applyMentions` and `EditSource` depend on; the fork already handles `*bold*`/`_it_`, blank lines and quotes.
- **[#520](https://github.com/gammons/slk/pull/520): `slk --open`**: the fork already has `slk open` over `internal/opensocket`.
- **[#550](https://github.com/gammons/slk/pull/550): treat a shared DM's visit as global**: Enterprise Grid only.
- **[#503](https://github.com/gammons/slk/pull/503): Grid org session**: Enterprise Grid only.
- **[#494](https://github.com/gammons/slk/pull/494): Grid subteam info**: Enterprise Grid only, about 920 lines.
- **[#510](https://github.com/gammons/slk/pull/510): Windows SIGWINCH**: fixes `cmd/slk/cellpixels.go` from the declined #443, which the fork does not have.
- **[#529](https://github.com/gammons/slk/pull/529): configurable section order and default collapse**: cosmetic opt-in for config-sections mode only; changes `SectionDef.Order` to `*int` across 9 conflicting files.
- **[#554](https://github.com/gammons/slk/pull/554): repaint sixel avatar margins**: patches #495's sixel avatars, which the fork does not have.
- **[#557](https://github.com/gammons/slk/pull/557): repaint sixel images after scrolling**: builds on #554/#495 and repaints after a 700ms `tea.Tick` guess followed by a full-screen clear.
- **[#537](https://github.com/gammons/slk/pull/537): keep wrapped links clickable on every row**: feeds upstream's mouse link hit-testing (#358, declined); the fork's frames already reopen OSC 8 on each wrapped row.
- **[#552](https://github.com/gammons/slk/pull/552): Drafts row highlight**: restyles #524's Drafts row, which the fork does not have.
- **[#538](https://github.com/gammons/slk/pull/538): flake dev tools**: adds gopls, delve and golangci-lint to the nix develop shell; upstream tooling preference.
- **[#553](https://github.com/gammons/slk/pull/553): tolerate broken apt sources in CI**: upstream CI; the fork's recent CI failures were not at the apt step. Re-apply if they ever are.
