# Research: sources/llvm-project/llvm/test/MC/RISCV/invalid-attribute.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/invalid-attribute.s`
Negative tests for RISC-V `.attribute` parsing in ELF assembly. The file checks unknown attribute names, string-vs-numeric type mismatches, and several invalid `arch` strings, so its main purpose is validating the frontend contract around `Tag_RISCV_arch` and related attributes rather than instruction encoding.
