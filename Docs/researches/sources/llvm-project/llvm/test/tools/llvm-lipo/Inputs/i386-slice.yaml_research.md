# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-slice.yaml`
Purpose: minimal i386 Mach-O slice fixture with `_main`. Important fields mirror `CPU14-slice.yaml`: 32-bit segment, `LC_VERSION_MIN_MACOSX`, and basic symbol metadata. Integration role: canonical x86 32-bit slice for `llvm-lipo` single-arch and multi-arch tests. Risk/study note: useful as a clean control slice when debugging fat-binary layout issues.
