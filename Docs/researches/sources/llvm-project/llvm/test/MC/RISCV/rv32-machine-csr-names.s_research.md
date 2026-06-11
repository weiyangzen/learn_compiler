# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32-machine-csr-names.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-machine-csr-names.s`
rv32-specific machine CSR table coverage for high-half state, high-half counters/events, interrupt CSRs, PMP odd slots, and state-enable registers. The file is mostly repetitive by design: it ensures symbolic names and numeric encodings agree across a large slice of the rv32-only CSR namespace.
