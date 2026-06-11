# Research: sources/perfetto/ui/src/chrome_extension/index.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/index.ts`
Background/service-worker entrypoint for the extension. It gates enablement to Perfetto hosts, instantiates `ChromeTracingController` on external connect, handles version requests inline, and decodes binary request payloads via `binaryDecode()`. Integration is manifest-driven; risk is global singleton controller state across connections.
