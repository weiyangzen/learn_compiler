# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse2.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse2.s`
Purpose and integration: validates Znver2 modeling for SSE2, including FP double-precision, integer SIMD, MMX/XMM moves, fences, and cache-control/non-temporal instructions. It is a broad coverage test for the instruction-table view of `llvm-mca`.

Important symbols/configuration: same `llvm-mca`/`FileCheck` harness as SSE1, but with SSE2-heavy opcode families: `addpd/addsd`, `cvt*` conversions, `movdqa/movdqu`, `pack*`, `padd*`, `psll*`/`psrl*`/`psra*`, `punpck*`, `sqrtpd/sqrtsd`, `lfence/mfence`, `clflush`, `maskmovdqu`, and non-temporal stores like `movntdq/movntpd`.

Dependencies: tied to x86_64 Znver2 scheduling resources and to LLVM’s exact rendering of operand widths and aliases (`movntil`, `movntiq`, `%rcx` destinations printed as `%ecx` in some checks).

Risks and study notes: this file stresses several model edges at once: cache/fence ops are marked side-effecting, many integer-SIMD ops are low-latency single-uop cases, while `divpd/divsd` and `sqrtpd/sqrtsd` are expensive and dominate `Zn2FPU3`. The shift families are useful study points because immediate/register/memory variants are all listed and show that the memory form’s cost is mostly load-side rather than extra execution uOps.
