# Research: sources/perfetto/ui/src/frontend/error_dialog.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/error_dialog.ts`
- Purpose: centralized UI crash/error dialog system with special-case handling for known failure classes.
- Important symbols/config: `maybeShowErrorDialog`, throttling via `MIN_REPORT_PERIOD_MS`, `ErrorDialogComponent`, trace upload flow through `GcsUploader`, and helper dialogs for OOM/WebUSB/ABT/RPC/etc.
- Dependencies/integration: consumes `ErrorDetails`, modals, router, app trace source state, source-map stack rewriting, and theme widgets.
- Risks/study notes: behavior is heavily message-string-based, so upstream text changes can break error classification. Upload flow is internal-user gated and mutates UI state asynchronously via uploader callbacks.
