# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64-user-csr-names.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64-user-csr-names.s`
RV64 CSR-numbering test for RV32-only user-mode high-half counters (`cycleh`, `timeh`, `instreth`, `hpmcounter*h`). It parallels the machine CSR file and ensures numeric encoding/disassembly remains stable on RV64.
