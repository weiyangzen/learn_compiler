# Research: sources/llvm-project/mlir/include/mlir/Transforms/Passes.td

## Purpose
Defines the TableGen pass registry for MLIR's core transform passes, including summaries, descriptions, options, statistics, and dependent dialects.

## Important APIs/Data Structures
Pass definitions include `CanonicalizerPass`, `ControlFlowSinkPass`, `CSEPass`, `TrivialDeadCodeEliminationPass`, `RemoveDeadValuesPass`, `PrintIRPass`, `GenerateRuntimeVerificationPass`, `InlinerPass`, `LocationSnapshot`, LICM passes, `Mem2Reg`, `PrintOpStatsPass`, `SCCPPass`, `SROA`, debug/symbol passes, `ViewOpGraphPass`, `TopologicalSortPass`, `CompositeFixedPointPass`, and `BubbleDownMemorySpaceCasts`.

## Control Flow
TableGen consumes these definitions to generate C++ pass declarations, option parsing, statistics plumbing, and registration code. The pass descriptions also document pipeline behavior such as greedy canonicalization fixpoints, SCC inliner iteration limits, full liveness-based dead value removal, and interface-driven memory-space cast bubbling.

## Dependencies
Includes `mlir/Pass/PassBase.td` and `mlir/Rewrite/PassUtil.td`. Some passes declare dependent dialects, notably `RemoveDeadValuesPass` depending on `ub::UBDialect`.

## Integration Points
Generated output is included by `Passes.h` and pass implementation files. Command-line tools such as `mlir-opt` use the generated pass names and options. Dialects integrate by providing canonicalization patterns, memory slot interfaces, runtime verification interfaces, symbol interfaces, and memory space cast interfaces.

## Risks
Option defaults encode behavior that users may rely on, such as canonicalizer max iterations, default inliner pipeline `"canonicalize"`, and mem2reg region simplification. Documentation typos or mismatches with implementation can mislead users. Interface-driven passes depend heavily on dialect implementations for legality and correctness.

## Test/Build Signals
TableGen generation is the primary build signal. Tests should cover option parsing for each configured option, statistics emission, dependent dialect loading, and representative behavior for passes with detailed semantics such as remove-dead-values, mem2reg, SROA, location snapshot, view-op-graph, and bubble-down-memory-space-casts.
