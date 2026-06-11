# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/index.ts`
- Purpose: plugin entrypoint that registers a trace overview page and sidebar link.
- Important symbols: plugin id `dev.perfetto.TraceInfoPage`; route `/info`; sidebar item `Overview`.
- Dependencies: Mithril, `TraceInfoPage` component, `Trace.pages`, `Trace.sidebar`.
- Integration role: mounts the multi-tab trace information UI into the current-trace navigation.
- Study note: all data loading and per-tab logic live in submodules.
