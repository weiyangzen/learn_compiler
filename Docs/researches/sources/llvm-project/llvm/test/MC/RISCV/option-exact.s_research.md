# Research: sources/llvm-project/llvm/test/MC/RISCV/option-exact.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-exact.s`
End-to-end exact-mode toggle test on rv32/rv64 with `+c,+relax`. It demonstrates that `.option exact` disables auto-compression, branch relaxation, and `R_RISCV_RELAX` emission while still allowing explicitly written compressed instructions, and `.option noexact` restores default behavior; the integration role is assembler mode-state management across multiple lowering paths.
