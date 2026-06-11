# Research: sources/llvm-project/llvm/test/MC/RISCV/user-csr-names.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/user-csr-names.s`
Purpose: validates user-level CSR symbolic names and aliases. Important symbols/config: `cycle/time/instret`, `ssp`, and `hpmcounter3` through `hpmcounter31`, with numeric CSR equivalents and alias disassembly like `rdcycle/rdtime/rdinstret`. Dependencies/integration: exercises CSR name table and alias printer across RV32/RV64; risk/study note: large repetitive mapping, good at catching table drift.
