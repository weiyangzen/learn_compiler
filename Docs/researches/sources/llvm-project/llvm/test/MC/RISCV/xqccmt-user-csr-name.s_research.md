# Research: sources/llvm-project/llvm/test/MC/RISCV/xqccmt-user-csr-name.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-user-csr-name.s`
Purpose: verifies symbolic CSR name `jvt` under `+experimental-xqccmt`. Important symbols/config: named CSR and numeric `0x017`, with disassembly aliasing back to `csrr`. Dependencies/integration: ensures extension-specific CSR table entries exist on RV32/RV64; risk/study note: single-CSR mapping test.
