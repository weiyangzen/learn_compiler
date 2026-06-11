# Research: sources/perfetto/ui/src/widgets/flamegraph.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/flamegraph.ts`
- Purpose: large interactive flamegraph viewer with filtering, pivoting, zoom, canvas rendering, tooltip actions, and copy/export helpers.
- Key symbols: schema/state types (`FLAMEGRAPH_FILTER_SCHEMA`, `FLAMEGRAPH_VIEW_SCHEMA`, `FLAMEGRAPH_STATE_SCHEMA`), core data types (`FlamegraphNode`, `FlamegraphQueryData`), `Flamegraph` component state, `computeRenderNodes()`, filter parsing (`splitFilters`, `parseFilter`), display helpers, and cached color generation.
- Dependencies/integration: pulls in many sibling widgets (`Button`, `Chip`, `Popup`, `Select`, `TagInput`, `RadioGroup`, `VirtualOverlayCanvas`, `PopupMenu`, etc.), `zod` for serializable state shape, and multiple base helpers (`Monitor`, `hash`, geometry/color/assert utilities).
- Risks/study: this file mixes state management, UI composition, and canvas rendering in one unit; copy-stack helpers walk `nodes` by repeated `find()`, tooltip/canvas hover state is manually synchronized, and filters/pivot state have many special cases worth tracing before modification.
