# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExampleTraces/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExampleTraces/index.ts`
- Purpose: exposes quick-open commands for two hosted example traces.
- Important symbols/config: `EXAMPLE_ANDROID_TRACE_URL`, `EXAMPLE_CHROME_TRACE_URL`; `openTraceUrl()` logs analytics then calls `AppImpl.instance.openTraceFromUrl`.
- Dependencies/integration/risks: registers sidebar items in `trace_files` using semantic icons. Risk: URLs are hard-coded remote dependencies; failure handling is delegated elsewhere.
