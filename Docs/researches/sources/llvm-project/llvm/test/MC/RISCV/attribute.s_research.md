# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute.s`
Purpose: basic `.attribute` directive round-trip for stack alignment, normalized arch, unaligned access, privilege spec fields, and atomic ABI. Important tags are 4, 5, 6, 8, 10, 12, and 14. Integration role: generic assembler attribute parsing/printing coverage, with optional `-riscv-add-build-attributes`. Risk/study note: arch normalization here also implicitly checks `c` expands to `zca`.
