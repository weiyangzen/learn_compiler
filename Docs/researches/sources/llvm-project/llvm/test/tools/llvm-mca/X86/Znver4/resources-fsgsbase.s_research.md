# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-fsgsbase.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-fsgsbase.s`
Purpose: tests privileged-ish FS/GS base instructions `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32- and 64-bit forms. Important checks are extreme modeled costs and semantics: every instruction is `100` uOps, latency `100`, throughput `25.00`, marked as load, store, and having side effects. Integration role: prevents `llvm-mca` from accidentally modeling these as ordinary register moves. Study note: this file is primarily about semantic conservatism in the scheduler model rather than realistic throughput analysis.
