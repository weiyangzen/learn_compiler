# Research: sources/perfetto/ui/src/frontend/android_bug_tool.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/android_bug_tool.ts`
- Purpose: loads a trace attachment exposed by the Android Bug Tool Chrome extension and converts it into a `File`.
- Important symbols/config: extension ID constant, message enum, `ConvertObjectUrlResponse`, `TraceFromBuganizer`, and `loadAndroidBugToolInfo()`.
- Dependencies/integration: uses `chrome.runtime.sendMessage`, then `fetch` on returned object URLs, and resolves a deferred promise with issue metadata plus the first attachment.
- Risks/study notes: only the first attachment is surfaced. Callback error paths throw inside the async message callback rather than rejecting `deferred`, which could leave callers hanging depending on runtime behavior.
