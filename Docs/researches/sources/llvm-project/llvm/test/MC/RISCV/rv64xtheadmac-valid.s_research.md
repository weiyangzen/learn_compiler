# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmac-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmac-valid.s`
Straight encoding smoke test for T-Head MAC instructions `th.mula`, `th.mulah`, `th.mulaw`, `th.muls`, `th.mulsh`, `th.mulsw`. It depends only on `+xtheadmac` and round-trip disassembly; risk is no invalid coverage in this subset.
