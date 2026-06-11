# Research: sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-invalid.s`
Negative test for compressed hint-space rules: invalid zero/nonzero immediates, illegal use of `x0` for some forms, and RV32-only shift-limit behavior. It is mostly diagnostic coverage for the compressed parser’s special-case hint encodings.
