# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse1.s

Source group: `group-007088-40cc4a2f3ef7`
Grouped report: `Docs/researches/groups/group-007088-40cc4a2f3ef7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse1.s`
- Purpose: broad SSE1-era coverage spanning packed/scalar FP arithmetic, comparisons, MMX/XMM conversions, MXCSR state ops, non-temporal stores, prefetch hints, reciprocal/sqrt approximations, fences, and several MMX extension instructions that were bundled into this test.
- Important configuration: same x86_64 `llvm-mca` table run; `cmpps $0` and `cmpss $0` are checked in canonicalized form as `cmpeqps`/`cmpeqss`, so the test also locks down asm-printer normalization.
- Dependencies and integration role: exercises many scheduler classes at once, especially FP divider usage (`div*`/`sqrt*` dominate `SBFPDivider`), load/store pressure via `SBPort23`, stateful ops like `ldmxcsr/stmxcsr`, and mixed-domain instructions like `cvtpi2ps`, `cvtps2pi`, `maskmovq`, and `movntq`.
- Risks and study notes: this file is intentionally wide, so backend changes can create many unrelated diffs; the most informative study pattern is register vs memory form deltas, plus the special handling of side-effecting instructions and the much higher cost of divide/sqrt relative to add/min/max/logic.
