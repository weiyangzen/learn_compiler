# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-diagnostics.s`
Purpose: extensive negative coverage for byte-prefetch `prfb`. It validates prefetch hint parsing, scalar+VL immediate bounds, scalar index register restrictions, scalar+vector addressing forms, vector+immediate bounds `[0,31]`, restricted predicates, and movprfx incompatibility. Risk: prefetch instructions have many address syntaxes, so this file is a key contract for operand matcher specificity.
