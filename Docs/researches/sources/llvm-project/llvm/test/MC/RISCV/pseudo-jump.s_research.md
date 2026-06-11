# Research: sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/pseudo-jump.s`
Positive lowering tests for `jump foo, reg`. The pseudo expands to a call-style AUIPC/JR sequence with `R_RISCV_CALL_PLT`, handles a symbol named `zero` correctly, and supports local backward labels; study this alongside `pseudo-jump-invalid.s` to see the accepted target forms and lowering contract.
