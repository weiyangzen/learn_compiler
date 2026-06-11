# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-x86_64.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-x86_64.yaml`
Purpose: x86_64 variant of the COFF DWARF smoke test. It uses `IMAGE_FILE_MACHINE_AMD64` with `IMAGE_REL_AMD64_SECREL` relocations into a minimal `.debug_info` CU; integration is COFF/x86_64 relocation support in the DWARF reader, and this file serves as the baseline counterpart to the ARM and i386 variants.
