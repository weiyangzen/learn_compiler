# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7_i386_non_default_alignment.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7_i386_non_default_alignment.yaml`
Purpose: fat Mach-O fixture combining armv7 and i386 slices with different fat-header `align` values (`4` and `12`). Important structures are the `FatHeader`, per-arch offsets/sizes, and the embedded Mach-O slices. Dependencies are `yaml2obj` fat-Mach-O support and lipo’s alignment preservation/reporting logic. Integration role: specifically targets non-default slice alignment handling in universal binaries. Risk/study note: alignment fields are the point of the test; modifying embedded slices is less important than preserving fat-header semantics.
