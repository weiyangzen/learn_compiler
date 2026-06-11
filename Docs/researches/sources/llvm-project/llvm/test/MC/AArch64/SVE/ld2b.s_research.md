# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b.s`
Positive `ld2b` encode/disassemble coverage shared by SVE and SME. The file uses base-only, scalar+scalar, and `mul vl` forms, and the dependency chain (`llvm-mc` -> object -> `llvm-objdump` -> `FileCheck`) makes it a direct integration test for both parser and printer.
