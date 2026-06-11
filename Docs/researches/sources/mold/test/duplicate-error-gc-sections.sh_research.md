# Research: sources/mold/test/duplicate-error-gc-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/duplicate-error-gc-sections.sh`
Purpose: ensures duplicate symbol errors are not suppressed by `-gc-sections`. Important symbols/config: linking `a.o` twice should fail with duplicate `foo`, with and without section GC. Dependencies/integration: skips TSAN-instrumented mold builds. Risks/study notes: GC must not mask symbol-table conflicts established earlier.
