# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcili-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcili-invalid.s`
Negative tests for Qualcomm large-immediate loads `qc.e.li` and `qc.li`. It enforces nonzero destination registers, operand count, full 32-bit/unsigned range for `qc.e.li`, narrower signed 20-bit range or `%qc.abs20(symbol)` requirement for `qc.li`, and feature gating. Integration role is operand-kind and relocation-specifier validation. Risk: the diagnostic for `qc.li` packs both symbol-specifier and range rules into one message, so backend wording changes will be visible here. Study note: `qc.li` is not just a bigger `addi`; it has a dedicated relocation form.
