# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32i-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32i-aliases-valid.s`
Large positive alias-expansion matrix for RV32 pseudos: `li`, `la`, `lla`, high-counter CSR aliases, zero-offset load/store aliases, sign/zero-extension pseudos, and relocation-bearing `%lo/%pcrel_lo` cases. Integration role is round-trip alias/canonical mapping via both assembly and objdump; main risk is breadth-induced maintenance cost when pseudo-lowering changes.
