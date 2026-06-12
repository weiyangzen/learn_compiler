# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/LoopPipelining.cpp

## Purpose
This file implements software pipelining for `scf.for`. Given a user-provided operation schedule, it rewrites a loop into prologue operations, a pipelined kernel loop, and optionally an epilogue, while preserving loop-carried values and cross-stage live ranges.

## Important APIs/data structures
- `mlir::scf::pipelineForLoop(RewriterBase &, ForOp, const PipeliningOption &, bool *)` is the main transformation API.
- `populateSCFLoopPipeliningPatterns(RewritePatternSet &, const PipeliningOption &)` registers pattern support.
- `LoopPipelinerInternal` holds loop bounds, stages, operation order, dynamic-loop state, predicate/annotation callbacks, and `valueMapping`.
- `PipeliningOption` supplies the schedule callback, dynamic-loop support flag, epilogue peeling flag, predicate builder, and annotation callback.
- `LiverangeInfo` records definition and last-use stages for values that must be carried through the kernel.

## Control Flow
Initialization asks the option schedule function for `(operation, stage)` pairs, computes `maxStage`, validates static or dynamic trip counts, checks predicate requirements, verifies every top-level body op is scheduled, rejects nested-region scheduled ops, and validates producer-before-consumer order after accounting for loop-carried distance. Prologue emission clones staged operations for ramp-up iterations and predicates them for dynamic loops. The kernel loop is built with iter args for original loop-carried values plus additional cross-stage versions. Kernel creation clones operations in scheduled order, remaps induction variables and staged operands, adds predicates when the epilogue is not peeled, and yields loop-carried and cross-stage values. If requested, epilogue emission computes remaining iteration predicates and clones the tail stages, then original loop uses are replaced by the final values.

## Dependencies
The file depends on arith ops for index arithmetic, comparisons, selects, and division; SCF IR and utils; SCF transform and pattern declarations; `IRMapping`; pattern rewriting; region utilities for nested operand discovery; `llvm::MapVector`; and debug logging.

## Integration Points
The transform is driven by `PipeliningOption`, so downstream dialect-specific passes can choose schedules, create predicated wrappers, and attach annotations. It integrates with SCF pattern infrastructure through `ForLoopPipeliningPattern`, which is declared outside this file. The emitted IR uses ordinary `scf.for`, `scf.yield`, and arith operations, making later canonicalization and DCE important cleanup stages.

## Risks
The transform rejects unsigned loops and many dependency forms. It assumes scheduled operations are in the loop body block and excludes the terminator. Dynamic loops require a predicate function unless the implementation can safely peel the epilogue; a missing or incorrect predicate callback can produce invalid or semantically wrong IR. Cross-stage value bookkeeping is intricate, especially for loop-carried values used outside the loop. The implementation assumes loop-carried dependencies are at distance one or defined outside the loop.

## Test/build signals
Tests should cover static loops with peeled epilogues, dynamic loops with predicates, loops with iter args/results, cross-stage values spanning multiple stages, invalid schedules, missing stage assignments, and unsigned-loop rejection. Build coverage should include SCF, arith, region utilities, and pattern infrastructure. Runtime IR checks should verify prologue/kernel/epilogue ordering and final result replacement.
