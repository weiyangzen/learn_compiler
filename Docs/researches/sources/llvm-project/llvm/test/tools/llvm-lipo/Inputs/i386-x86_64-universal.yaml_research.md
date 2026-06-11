# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-x86_64-universal.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-x86_64-universal.yaml`
Purpose: two-architecture universal binary fixture for i386 and x86_64. Important data is the `FatArchs` table and minimal embedded slices for each architecture. Integration role: simpler universal-binary coverage than the four-arch variant, likely for common dual-arch behaviors. Risk/study note: a good baseline when isolating issues unrelated to ARM slice handling.
