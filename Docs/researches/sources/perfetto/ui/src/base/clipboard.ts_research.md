# Research: sources/perfetto/ui/src/base/clipboard.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/clipboard.ts`
- Purpose: safe wrapper for copying text via the Clipboard API.
- Important symbol: `copyToClipboard(text: string): Promise<void>`.
- Dependencies: `navigator.clipboard.writeText`, `console.error`.
- Integration role: isolates clipboard failures and prevents them from propagating to callers.
- Risks: failures are swallowed after logging; callers cannot distinguish success from failure by return value alone.
- Study notes: browser permission/security-context issues will surface only through console logging here.
