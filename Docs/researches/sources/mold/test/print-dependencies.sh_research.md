# Research: sources/mold/test/print-dependencies.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/print-dependencies.sh`
Purpose: verifies `--print-dependencies` prints a symbol-resolution dependency line. Important symbols/config: `b.o` references `foo`, `a.o` defines it; linker stdout must match `b.o.*a.o.*foo`. Dependencies/integration: diagnostic/trace output feature. Risks/study notes: useful for link graph introspection tooling.
