# Research: sources/llvm-project/llvm/test/MC/RISCV/supervisor-csr-names.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/supervisor-csr-names.s`
Purpose: validates supervisor CSR symbolic names against numeric encodings. Important symbols/config: broad set including `sstatus`, `sie`, `stvec`, `stimecmp`, `senvcfg`, `sscratch`, `satp`, `scontext`, `sstateen*`, AIA CSRs (`siselect`, `sireg*`, `stopei`, `stopi`), and control-transfer CSRs (`sctrctl/status/depth`), with alias disassembly to `csrr`. Dependencies/integration: tests CSR name table, numeric fallback, and alias printer on RV32/RV64; risk/study note: large mapping surface, valuable when CSR inventories change.
