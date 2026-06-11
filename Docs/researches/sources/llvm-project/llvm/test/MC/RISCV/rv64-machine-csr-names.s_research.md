# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64-machine-csr-names.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64-machine-csr-names.s`
RV64 CSR test showing RV32-only machine CSR names can still be encoded/disassembled numerically on RV64. It is effectively ABI/tooling coverage for numeric CSR handling, especially high-half counters and `pmpcfg1/3`.
