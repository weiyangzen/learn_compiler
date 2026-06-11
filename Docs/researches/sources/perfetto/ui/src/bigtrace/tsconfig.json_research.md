# Research: sources/perfetto/ui/src/bigtrace/tsconfig.json

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/tsconfig.json`
TypeScript config for the BigTrace subtree. It extends `../../tsconfig.base.json`, includes local sources plus `../types/`, excludes generated code, emits to `../../out/tsc/bigtrace`, and explicitly enables `dom`, `es2021`, and interop flags. Study note: explicit `lib` override is required because the default lib set would otherwise be replaced.
