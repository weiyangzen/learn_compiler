# Research: sources/mold/test/gnu-unique.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gnu-unique.sh`
Purpose: exercises linking objects built with and without GNU unique symbol semantics for inline variables. Important symbols/config: one object compiled `-fno-gnu-unique`, one `-fgnu-unique`, both define inline `foo`; runtime prints `foo=5`. Dependencies/integration: C++17 inline variable and symbol-binding compatibility regression. Risks/study notes: useful for mixed-toolchain/library scenarios.
