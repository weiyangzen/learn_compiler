# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-x86_64-armv7-arm64-universal.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/i386-x86_64-armv7-arm64-universal.yaml`
Purpose: four-architecture fat Mach-O fixture combining i386, x86_64, armv7, and arm64 slices. Important configuration is the `FatHeader`/`FatArchs` table with distinct offsets, sizes, and alignments, plus embedded per-arch minimal Mach-O objects. Dependencies are fat-Mach-O parsing and architecture-name mapping. Integration role: central universal-binary fixture for lipo tests that need selection/listing across desktop and mobile architectures. Risk/study note: it tests composition more than deep per-slice semantics, so embedded slices are intentionally simple.
