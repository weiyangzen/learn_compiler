# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-hi-read-advance.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-hi-read-advance.s`
- Purpose: PR51495 regression for MULX high-half dependency timing on RM forms; verifies that consumers of the low result wait the correct amount.
- Important configuration: two `LLVM-MCA` regions, Skylake, `-timeline -iterations=1`. Region splitting lets one file test both 32-bit and 64-bit RM forms independently.
- Important symbols/content: `mulxl (%rdi), %eax, %ecx` then `add %eax, %eax`; second region is `mulxq (%rdi), %rax, %rcx` then `add %rax, %rax`. Checks include distinct uOp counts for 32-bit vs 64-bit forms plus identical 9-cycle latency.
- Dependencies/integration: depends on correct read-advance / def-use modeling for BMI2 `mulx*`, especially the split outputs. Timeline and average wait time are the primary observables.
- Risks: subtle because the bug is about which output becomes ready when, not just total latency. A scheduler model that preserves totals but shifts operand-ready timing could still regress this scenario.
- Study notes: the consumer reads the low destination (`%eax`/`%rax`), so this file isolates low-result availability for memory-source MULX.
