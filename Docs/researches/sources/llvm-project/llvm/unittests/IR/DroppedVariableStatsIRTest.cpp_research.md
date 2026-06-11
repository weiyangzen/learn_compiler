# Research: sources/llvm-project/llvm/unittests/IR/DroppedVariableStatsIRTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DroppedVariableStatsIRTest.cpp`
Purpose: validates `DroppedVariableStatsIR` heuristics for deciding whether an optimization pass truly dropped variable location info.

Important symbols/configuration: local `parseIR`; `PassInstrumentationCallbacks`, `PassInstrumentation`; `DroppedVariableStatsIR Stats(true)` with `runBeforePass`/`runAfterPass`; debug records removed with `I.dropDbgRecords()`, optionally followed by `eraseFromParent()`.

Dependencies: asm parser, pass instrumentation, legacy/new pass manager headers, inst iteration, debug-record support on instructions. Tests rely on `#dbg_value` record syntax and debug scopes/inlined-at metadata in embedded IR.

Integration role: acts as a policy test for LLVM’s debug-info quality instrumentation, distinguishing acceptable disappearance of debug records from real regressions based on surviving instructions in same/child/inlined scopes.

Risks: scope reasoning is subtle. Results differ for unrelated scopes, child lexical scopes, and shared/non-shared `inlinedAt` chains. The tests simulate passes crudely by deleting the first instruction only, so they validate the scope-matching heuristic more than any real transform.

Study notes: read as a decision table. `BothDeleted` means no drop; `DbgValLost` means drop; `UnrelatedScopes` cancels the drop; `ChildScopes` reintroduces it; the last three tests refine behavior for `inlinedAt` relationships.
