# Research: sources/perfetto/ui/src/plugins/org.chromium.V8/v8_sources_tab.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.V8/v8_sources_tab.ts`
- Purpose: tab for browsing V8 JIT script sources, metadata, and per-script function listings.
- Important symbols/config: `V8_JS_SCRIPT_SCHEMA`, `V8_JS_FUNCTION_SCHEMA`, `QuerySlot`, `initialize()` creating `v8_js_script_view`, tabs `source/details/functions`, and search filter on script `name`.
- Dependencies: Mithril, `DataGrid`, `SQLDataSource`, `Editor`, `SplitPanel`, `Tabs`, `TextInput`, `Tree`, `CopyableLink`, and SQL module `v8.jit`.
- Integration role: combines one master list of scripts with lazy detail fetching for the selected script and a secondary grid filtered by `v8_js_script_id`.
- Risks: `initialize()` is fire-and-forget from the constructor; failures only leave a spinner/empty behavior path. SQL queries interpolate selected ids directly. The script list schema exposes full `source`, so careless column selection could be heavy.
