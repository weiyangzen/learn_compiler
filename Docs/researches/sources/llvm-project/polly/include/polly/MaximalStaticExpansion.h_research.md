# Research: sources/llvm-project/polly/include/polly/MaximalStaticExpansion.h

## Purpose

`MaximalStaticExpansion.h` declares a SCoP transformation for maximal static expansion. The transformation can create expanded/private storage to remove dependences or improve transformation freedom.

## Important APIs and Data Structures

- `void runMaximalStaticExpansion(Scop &S, DependenceAnalysis::Result &DI)` is the pass entry point.
- It operates on `Scop` and receives dependence-analysis state, implying it may both use and invalidate dependence results.

## Control Flow

The pass runs after dependence analysis in the Polly phase sequence. It inspects memory accesses and dependences, expands eligible storage locations across statement instances, updates the SCoP representation, and relies on dependence data to preserve semantics.

## Dependencies

The header includes `polly/DependenceInfo.h` for `DependenceAnalysis::Result` and the `Scop` declaration.

## Integration Points

`Pass/PhaseManager.h` includes a `MaximumStaticExtension` phase, likely corresponding to this pass despite the spelling difference in the enum. The transformation interacts with `ScopInfo` memory objects, dependence analysis, and later schedule/code generation phases.

## Risks

Expansion changes memory footprint and access relations. It can make dependence information stale and may introduce excessive storage if applied too broadly. Naming and schedule integration for generated copy or expanded arrays must remain consistent with code generation.

## Test and Build Signals

Tests should check dependence reduction, generated storage shape, and unchanged program behavior. Build signals include signature mismatches with `DependenceAnalysis::Result` or `Scop` memory-access update APIs.
