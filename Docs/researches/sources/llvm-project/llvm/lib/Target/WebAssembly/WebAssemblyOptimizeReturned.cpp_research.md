# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeReturned.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeReturned.cpp`
- Purpose: IR `FunctionPass` that propagates call results back into dominated uses of parameters marked with the `returned` attribute.
- Important symbols/config: class `OptimizeReturned`; visitor method `visitCallBase`; requires `DominatorTree`.
- Dependencies/integration: works before machine lowering, complementing target-specific local traffic reductions. It ignores constants and lifetime markers.
- Risks/study notes: always returns `true` from `runOnFunction`, even if no replacement occurred, so it may over-report modification. Semantics depend on precise dominance over `Use`, not just instruction order.
