# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64ih-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64ih-valid.s`
MC coverage for RV64-only hypervisor load/store forms `hlv.wu`, `hlv.d`, and `hsv.d` under `-mattr=+h`, with both assembly encoding checks and object/disassembly round-trips. It also hard-checks RV32 rejection messages, so its integration role is feature gating for `H` plus `RV64I`; study the dual syntax acceptance `(a1)` vs `0(a1)` and note the risk that only a small subset of RV64 `H` instructions is exercised here.
