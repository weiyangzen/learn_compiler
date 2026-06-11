# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-valid.s`
Purpose: positive encoding/disassembly checks for `cbo.clean`, `cbo.flush`, and `cbo.inval`. Important symbols/config: both bare `(reg)` and explicit `0(reg)` forms must encode identically. Dependencies/integration: verifies canonical printer behavior for cache-block management ops on RV32/RV64; risk/study note: intentionally excludes nonzero offsets because ISA forbids them.
