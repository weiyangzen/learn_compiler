# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-invalid.s`
Negative coverage for standard `Zcmp`, mirroring the `Xqccmp` cases but for the ratified extension names and parser. It stresses register-list grammar, required starting registers, allowed ranges, stack-adjustment legality, and malformed range syntax; this is one of the denser front-end diagnostic files in the set.
