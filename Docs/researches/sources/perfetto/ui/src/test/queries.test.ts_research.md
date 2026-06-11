# Research: sources/perfetto/ui/src/test/queries.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/queries.test.ts`
- Purpose: End-to-end coverage for omnibox query mode and full query page behavior, including SQL execution, history, ID-link navigation, and selection synchronization.
- Important symbols/config: Serial suite; uses `.pf-editor div[role=textbox]`, `ControlOrMeta+Enter`, drawer/tab helpers, and `page.evaluate` to inspect `self.app.trace!.selection.selection`.
- Dependencies/integration/risk: Integrates editor, SQL engine output tables, routing to `#!/query`/`#!/viewer`, and current-selection UI. Risk points are reliance on concrete selection kind `'track_event'`, table DOM structure, and toolbar masking for screenshots.
