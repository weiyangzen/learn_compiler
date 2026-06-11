# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-aes.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-aes.s`
- Purpose: instruction-table coverage for AES and AES-keygen instructions on Skylake, including memory-source variants.
- Important configuration: `llvm-mca -mcpu=skylake -instruction-tables`.
- Important symbols/content: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`. Checks show simple round ops as 1 uOp / 4 cycles, `aesimc` as heavier, and `aeskeygenassist` as very heavy (11 uOps, 20+ cycle latency, 6.00 throughput).
- Dependencies/integration: exercises the X86 AES scheduling model and load folding for memory operands. Resource-pressure checks highlight `SKLPort0` dominance and substantial `SKLPort5` use for keygen assist.
- Risks: this file is very model-specific; crypto instructions often receive tuning updates, and `aeskeygenassist` especially is expensive enough that small model changes will ripple through totals.
- Study notes: useful as a compact reference for which AES instructions are “normal SIMD ALU-like” versus unusually microcoded/heavy in the model.
