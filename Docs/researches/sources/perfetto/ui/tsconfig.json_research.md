# Research: sources/perfetto/ui/tsconfig.json

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/tsconfig.json`
Purpose: concrete UI TS project config layered on the base config; important settings are `include: src/**/*`, exclusions for generated/service-worker/test output paths, `outDir`, DOM/ES2022 libs, path fallback for `@tsundoku/micromodal_types`, and `esModuleInterop`/`allowSyntheticDefaultImports`. Dependencies: extends `tsconfig.base.json`; integration role is the local compile graph for the UI source tree. Risks/study notes: excluded generated directories imply other tooling owns those artifacts, and the wildcard `paths` rule is broad enough that resolution behavior is worth checking when debugging imports.
