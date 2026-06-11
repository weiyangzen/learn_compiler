# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-pclmul.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-pclmul.s`
Purpose: baseline carry-less multiply regression for legacy/XMM `pclmulqdq`. Important symbols/config: immediate `$11`, register and memory forms, 1 uOp/6-cycle/1.00 throughput for reg and 2 uOps/12-cycle for mem. Dependencies/integration: acts as the scalar/XMM counterpart to the AVX-512 VPCLMULQDQ tests and validates shared modeling assumptions. Risks/study notes: narrow coverage by design; it is chiefly a guard on latency/uOp counts and Port5 placement.
