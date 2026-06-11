# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse1.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse1.s`
- Purpose/integration: comprehensive SSE1/MMX-era instruction-table regression for arithmetic, logic, comparisons, scalar/vector converts, divides/square roots, moves, non-temporal stores, fences, MXCSR access, prefetches, and several MMX integer ops; it exercises register, memory, store, and side-effecting forms under a single Alder Lake P model.
- Risks/study notes: this file has many important outliers: zero-uOp register copies (`movaps`/`movups` reg-reg), very long-latency non-temporal stores (`movntps`/`movntq`), side-effecting `ldmxcsr`/`stmxcsr`/`sfence`, and mixed MMX/SSE conversion instructions with asymmetric 32/64-bit costs; it is a high-value canary for printer aliases, special flags, and schedule-table breadth, not just raw latency numbers.
