# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-arm64.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/coff-arm64.yaml`
Purpose: ARM64 variant of the simple COFF DWARF smoke test. It mirrors the ARM test but swaps in `IMAGE_FILE_MACHINE_ARM64` and `IMAGE_REL_ARM64_SECREL` relocations; integration is the same COFF DWARF reader on a different relocation flavor, and the study point is that the debug payload is identical while relocation semantics vary.
