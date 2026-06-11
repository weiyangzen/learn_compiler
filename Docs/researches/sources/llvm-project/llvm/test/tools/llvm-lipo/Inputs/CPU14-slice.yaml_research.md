# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/CPU14-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/CPU14-slice.yaml`
Purpose: minimal 32-bit Mach-O slice for CPU type `0x0000000e` with one `_main` symbol. Important configuration is `LC_SEGMENT`, `LC_VERSION_MIN_MACOSX`, `LC_SYMTAB`, and `LC_DYSYMTAB`. Integration role: provides architecture diversity for lipo tests with low metadata complexity. Risk/study note: because it is sparse, it covers architecture-tag handling more than loader-edge behavior.
