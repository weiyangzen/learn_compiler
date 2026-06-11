# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/modal_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/modal_demo.ts`
- Purpose: shows `showModal` usage in a simple case and in a more advanced logging/dynamic-content case.
- Important symbols/config: `ModalShowcase` class with static `counter`, static `log`, static `showModalDialog(staticContent)`, nested `CounterComponent`, promise returned from `showModal`, and modal button actions including recursive modal spawning.
- Dependencies/integration: `showModal`, `Button`, `Popup`, `Icons`, docs/showcase helpers.
- Risks: imperative DOM logging via `document.getElementById('mwlogs')`; nested/re-entrant modal creation is deliberate stress behavior. Dynamic content component keeps its own closure state.
- Study notes: demonstrates that modal content can be either static vnode content or a thunk returning a component, and that close lifecycle is observable via the returned promise.
