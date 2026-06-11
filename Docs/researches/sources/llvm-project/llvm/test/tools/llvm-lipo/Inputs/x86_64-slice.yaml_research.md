# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/x86_64-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/x86_64-slice.yaml`
Purpose: minimal x86_64 Mach-O slice fixture with one `_main` symbol. Important fields are 64-bit `LC_SEGMENT_64`, `LC_VERSION_MIN_MACOSX`, and standard symbol-table commands. Integration role: baseline 64-bit desktop slice for standalone and fat-binary lipo tests. Risk/study note: minimal enough to isolate architecture reporting and extraction logic.
