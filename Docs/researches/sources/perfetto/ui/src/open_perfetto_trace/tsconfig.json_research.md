# Research: sources/perfetto/ui/src/open_perfetto_trace/tsconfig.json

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/open_perfetto_trace/tsconfig.json`
- Purpose: TypeScript build config for the standalone open-trace library.
- Key symbols/config: extends `../../tsconfig.base.json`, `outDir` to `../../out/tsc/open_perfetto_trace`, explicit libs `dom` + `es2021`, `esModuleInterop`, `allowSyntheticDefaultImports`.
- Dependencies/integration: excludes generated code under `../gen/`.
- Risks/study notes: isolated tsconfig indicates this library is built separately from the main UI bundle.
