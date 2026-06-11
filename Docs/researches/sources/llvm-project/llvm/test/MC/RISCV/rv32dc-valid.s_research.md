# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32dc-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32dc-valid.s`
Positive RV32 compressed-double test for `c.fldsp`, `c.fsdsp`, `c.fld`, and `c.fsd`, accepted under both `+c,+d` and `+zcd,+d`. It verifies encodings, disassembly, and extension diagnostics when `C`/`D` are absent; useful note is that `Zcd` is treated as the precise enabling feature for these instructions.
