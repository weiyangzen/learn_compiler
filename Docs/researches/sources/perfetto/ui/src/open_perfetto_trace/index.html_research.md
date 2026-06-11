# Research: sources/perfetto/ui/src/open_perfetto_trace/index.html

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/open_perfetto_trace/index.html`
- Purpose: simple demo/manual test page for the standalone `open_perfetto_trace` library.
- Key symbols/config: predefined trace URL `<select>`, local file input, checkboxes for progress/new tab/hide sidebar, inline script calling global `open_perfetto_trace(...)`.
- Dependencies/integration: assumes `open_perfetto_trace_bundle.js` exposes a global function.
- Risks/study notes: purely imperative DOM script; no validation/error UI beyond whatever the library does.
