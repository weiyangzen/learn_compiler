# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisync-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisync-invalid.s`
Negative tests for Qualcomm sync/delay instructions. It checks ordinary immediate ranges for `qc.c.delay`, `qc.sync`, `qc.syncr`, `qc.syncwf`, `qc.syncwl`, plus enumerated-immediate constraints for compressed forms (`0,1,2,4,8,15,16,31`), operand counts, and feature gating. Integration role is parser diagnostics for a small synchronization hint extension. Risk: compressed-form legal sets are encoded directly in diagnostics, so message wording must stay exact. Study note: the compressed forms are not just range-restricted; they accept a sparse constant set.
