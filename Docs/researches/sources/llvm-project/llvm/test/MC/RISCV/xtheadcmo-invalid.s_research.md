# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadcmo-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadcmo-invalid.s`
Negative tests for T-Head cache-management operations. It checks missing-operand errors for register-taking cache ops and rejects extraneous operands on zero-operand global-cache commands like `th.dcache.call`, `th.icache.iall`, and `th.l2cache.ciall`. Integration role is parser diagnostics for the `xtheadcmo` extension’s split between register-addressed and global forms. Risk: it does not test feature gating because the extension is enabled in all runs. Study note: the file cleanly partitions per-address operations from whole-cache operations.
