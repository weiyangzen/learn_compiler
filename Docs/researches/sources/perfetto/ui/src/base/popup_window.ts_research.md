# Research: sources/perfetto/ui/src/base/popup_window.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/popup_window.ts`
Purpose: open a popup-style tab and resolve whether it closed successfully before timeout. Important symbols: `PopupArgs`, `showPopupWindow()`, `DEFAULT_TIMEOUT_MS`, polling via `setInterval`. Dependencies/integration: uses browser `window.open`, `performance.now`, and local `defer()`. Risks/study notes: closure is inferred by polling `popup.closed`; blocked popups and timeout both resolve `false`, and the returned object is treated as a promise-like deferred.
