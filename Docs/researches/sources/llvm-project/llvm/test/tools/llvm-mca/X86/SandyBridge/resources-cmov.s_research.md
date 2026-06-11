# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-cmov.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-cmov.s`
- Purpose: validates `cmovcc` instruction-table entries across 16 condition codes and 16/32/64-bit destination widths, for both register and memory-source forms.
- Important symbols/configuration: the `RUN` line targets Sandy Bridge; the checks show most `cmovcc` register forms as `2` uOps, `2` latency, `0.67` throughput, while `be/a` variants cost more (`3` uOps, `3` latency, `1.00` throughput). Memory forms add one uOp, add load latency, and use `SBPort23`.
- Dependencies and integration: depends on X86 condition-code parsing, llvm-mca’s modeling of partial-width vs full-width `cmov`, and FileCheck’s exact mnemonic spellings. Integration-wise, this is a targeted regression suite for branchless flag-dependent moves in the integer backend model.
- Risks: broad repetition makes it easy to miss anomalous cases; the asymmetry where only some conditions (`cmovbe*`, `cmova*`) are more expensive is exactly the kind of detail likely to regress silently if the scheduler tables are refactored. Since all forms are hand-enumerated, omissions are easy if new aliases/printer behavior changes.
- Study notes: the file is good for spotting invariant behavior across operand sizes and for seeing that memory-source cost is mostly “base cmov cost + load-port pressure”.
