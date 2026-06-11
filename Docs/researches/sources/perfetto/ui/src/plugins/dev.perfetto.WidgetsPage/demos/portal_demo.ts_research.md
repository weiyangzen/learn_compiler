# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/portal_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/portal_demo.ts`
- Purpose: minimal demo of `Portal` rendering outside normal DOM flow, with positioning/z-index toggles.
- Important symbols/config: `PortalButton()` closure with `portalOpen`, attrs `zIndex`, `absolute`, `top`, and portal `style`.
- Dependencies/integration: `Portal`, `Button`, showcase harness.
- Risks/study notes: a clean example of imperative overlay placement knobs; state is local to the component closure and toggled by button press.
