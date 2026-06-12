# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/LivenessAnalysis.cpp

## Purpose
Implements sparse backward-style liveness analysis for values, plus a `RunLivenessAnalysis` convenience wrapper.

## Important APIs/data structures
`Liveness` stores a boolean live state with `markLive` and `meet`. `LivenessAnalysis` derives from sparse backward dataflow and handles operations, branch operands, call operands, non-control-flow region arguments, and exit states. `RunLivenessAnalysis` loads baseline analyses and exposes `getLiveness`.

## Control Flow
Operations that are not trivially dead mark operands live. If any result is live, all operands are considered used to compute it and become live. Non-forwarded branch operands are handled according to branch/region-branch semantics. Non-forwarded call operands are live. Region arguments become live when parent results are live or parent effects require operands. Exit states mark public/unknown returned values live. The wrapper runs the solver and explicitly creates dead states for values in unreachable code that the framework did not visit.

## Dependencies
Depends on symbol tables, sparse analysis, dataflow utilities/framework, operation/value APIs, call and side-effect interfaces, and LLVM debug logging.

## Integration Points
`RemoveDeadValuesPass` and similar optimizations use this analysis to remove non-live operands, arguments, results, and operations. It relies on dead-code analysis and sparse backward control-flow plumbing for branch and call forwarding.

## Risks
The operation model assumes each operand may compute each result, which is conservative. Unknown public/external call flows mark values live. Unreachable values require explicit post-processing in the wrapper to distinguish missing states from live states.

## Test/build signals
Tests should cover side-effecting ops, trivially dead ops, live result back-propagation, public returns, branch and region-branch operands, external calls, callable returns, and unreachable code state creation.
