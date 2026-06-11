# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_demo.ts`
- Purpose: broad feature demo and lightweight docs for `Button`, covering variants, intents, icons, loading/disabled/active states, inline placement, tooltip, and grid comparison.
- Important symbols/config: `renderButtonDemo()`, `ButtonVariant`, `Intent`, `EnumOption`, `showAsGrid`, `rounded`, `compact`, `loading`, `tooltip`; grid mode enumerates all `Intent` and `ButtonVariant` values.
- Dependencies/integration: relies on `Button`, `CodeSnippet`, shared widget-showcase helpers, and console logging for click handling.
- Risks/study notes: `label: (label ? 'Button' : undefined) as string` hints around typing friction; grid mode is good for visual QA of cross-product styling but does not verify behavior beyond render.
