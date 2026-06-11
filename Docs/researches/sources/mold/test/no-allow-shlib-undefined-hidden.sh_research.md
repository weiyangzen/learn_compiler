# Research: sources/mold/test/no-allow-shlib-undefined-hidden.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined-hidden.sh`
Purpose: ensures hidden symbols in static objects do not count as satisfying DSO undefined references under `--no-allow-shlib-undefined`. Important symbols/config: hidden `foo` in `a.o`, `libbar.so` calls `foo`; final executable link must fail with `undefined symbol: foo`. Dependencies/integration: visibility-aware shared-lib undefined checking. Risks/study notes: comments clearly explain the runtime rationale.
