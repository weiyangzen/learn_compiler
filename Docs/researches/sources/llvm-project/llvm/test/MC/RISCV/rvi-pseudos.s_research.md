# Research: sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos.s`
Major pseudo-expansion test for integer address and TLS materialization: `lla`, `lga`, `la`, `la.tls.ie`, `la.tls.gd`, and PC-relative symbol-based loads/stores. Important configuration is PIC vs non-PIC and RV32 vs RV64 load width (`lw` vs `ld` for GOT/TLS IE); this file is highly ABI/relocation relevant.
