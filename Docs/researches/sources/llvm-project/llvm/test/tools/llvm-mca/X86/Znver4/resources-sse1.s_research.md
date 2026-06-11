# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse1.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse1.s`
Purpose: large Znver4 regression suite for SSE1 plus MMX-adjacent instructions that remain reachable in this ISA subset, including arithmetic, comparisons, conversions, moves, cache-control, prefetch, reciprocal/sqrt, and fence/state instructions.

Important symbols/configuration: extensive opcode coverage across scalar and packed FP (`addps/addss`, `div*`, `sqrt*`, `rcp*`, `rsqrt*`), comparisons (`cmpps/cmpss`, `comiss/ucomiss`), conversions between GPR/XMM/MMX, move variants (`movaps/movups/movhps/movlps/movntps`), MMX ops like `pavgb`, `psadbw`, and state instructions (`ldmxcsr`, `stmxcsr`, `sfence`, `maskmovq`). `cmpps/cmp ss` source `$0` normalizes to `cmpeq*` in checks.

Dependencies/integration: depends on broad Znver4 FP/vector/MMX scheduling coverage and on `llvm-mca`’s textual canonicalization of mnemonics and operand widths.

Observed model behavior: pure moves often have latency `0` or `1`; packed/scalar add/mul are modest (`3` latency, `0.50` throughput), divides/sqrts are much slower. Memory forms usually add `MayLoad` and substantial latency while consuming `Zn4FP45`, AGUs, and load/LSU resources. Fences/state ops are side-effecting and modeled specially: `ldmxcsr`, `stmxcsr`, `sfence`, `movntq`, `maskmovq` stand out. Resource-pressure totals show heavy FP1/FP2 usage across the suite.

Risks/study notes: this is highly brittle because it hard-codes many canonicalized spellings and detailed pressure splits. It is one of the best visible reference files for understanding how LLVM maps legacy SSE1/MMX operations onto Znver4 execution resources.
