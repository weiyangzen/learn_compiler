# Research: sources/perfetto/ui/src/components/flamegraph_panel.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/flamegraph_panel.ts`
- Purpose: Mithril lifecycle wrapper around `QueryFlamegraph` so callers can render flamegraphs without manually managing async disposal.
- Important symbols: `FlamegraphPanelAttrs`, `FlamegraphPanel`, `lastTrace`, `lastDeps`.
- Dependencies/integration: constructs `QueryFlamegraph`, forwards `metrics`, `state`, and `onStateChange`, and optionally holds `AsyncDisposable` dependencies alive.
- Risks/study notes: instance recreation is keyed by `trace` identity and `dependencies` array identity, so logically identical but newly allocated arrays trigger disposal/rebuild.
