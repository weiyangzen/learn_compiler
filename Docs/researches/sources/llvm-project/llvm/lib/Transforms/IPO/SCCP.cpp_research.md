# Research: sources/llvm-project/llvm/lib/Transforms/IPO/SCCP.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/SCCP.cpp`
Purpose: implements interprocedural SCCP/IPSCCP, combining sparse conditional constant propagation with limited interprocedural reasoning over arguments, returns, and globals, plus optional function specialization iterations.

Important symbols/configuration:
- Core worker is `runIPSCCP`, parameterized by analysis getters and `IsFuncSpecEnabled`.
- `SCCPSolver` drives lattice solving; `FunctionSpecializer` may re-run up to `FuncSpecMaxIters`.
- `findReturnsToZap` identifies returns that can be replaced by poison after all users have concrete lattice results.
- Statistics track argument elimination, global const discovery, dead blocks, removed/replaced instructions.

Dependencies:
- Requires `TargetLibraryInfo`, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, `BlockFrequencyInfo`.
- Uses `DomTreeUpdater`, `changeToUnreachable`, and solver helpers like `simplifyInstsInBlock`, `removeNonFeasibleEdges`, `removeSSACopies`.

Integration role:
- Marks trackable functions/globals, solves once, optionally specializes functions iteratively, then rewrites IR module-wide.
- Updates memory effects when pointer arguments become constant, preserving soundness for functions/calls whose memory behavior may now include globals.
- Infers attributes after solving (`inferReturnAttributes`, `inferArgAttributes`) and cleans up `Returned`/UB-implying attrs when zapping returns.

Risks:
- Return zapping is guarded carefully, but depends on solver knowledge that all live users have concrete values; incorrect tracking would be serious.
- Dead block deletion is split across unreachable rewriting, edge removal, and DT/PDT updates; analysis preservation is partial, not full.
- Replacing loads from proven-constant globals with poison before erasing the global assumes remaining users are only load/store at this point.

Study notes:
- The control flow is linear: seed solver -> `solveWhileResolvedUndefsIn` -> specialize -> rewrite executable/dead blocks -> zap returns -> remove constant globals.
- The function specialization hook is important: this is not just classic SCCP, but an IPO pipeline stage that can expose more constants across newly specialized clones.
