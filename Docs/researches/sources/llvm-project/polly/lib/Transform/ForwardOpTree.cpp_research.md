# Research: sources/llvm-project/polly/lib/Transform/ForwardOpTree.cpp

## Purpose

`ForwardOpTree.cpp` implements operand-tree forwarding between Polly statements. It copies or redirects values into the statement where they are needed, reducing scalar dependences and enabling later simplification of temporary scalar storage.

## Important APIs and Data Structures

- `polly::runForwardOpTree(Scop &S)` is the public pass entry point.
- Options include known-content analysis, PHI normalization, max ISL operations, and result printing.
- `ForwardingDecision` classifies whether forwarding is impossible, trivial, profitable, or not applicable.
- `ForwardingAction` stores a decision, execution callback, and dependent forwarding keys.
- `ForwardOpTreeImpl` derives from `ZoneAlgorithm` and owns memoized actions, known-content maps, translator maps, counters, and the modified flag.

## Control Flow

`runForwardOpTree` creates an ISL operation quota guard, optionally computes known array contents, then walks scalar read accesses and operand trees looking for values that can be forwarded into target statements. Forwarding can copy instructions, reuse or create array read accesses for known loads, reload values from known elements, and recursively satisfy dependencies before executing an action. After transformation it updates statistics and optionally prints the resulting SCoP.

## Dependencies

The implementation depends on Polly `ScopBuilder`, `ScopInfo`, `VirtualInstruction`, `ZoneAlgo`, `GICHelper`, ISL tools/streaming, options/debug support, LLVM `LoopInfo`, `ValueTracking`, instruction classes, casting, statistics, and command-line support.

## Integration Points

`RegisterPasses.cpp` enables this pass through the default Polly pipeline when `polly-enable-optree` is true. It runs on constructed SCoPs and mutates statement instruction lists and `MemoryAccess` objects. Its output feeds simplification, DeLICM, scheduling, dependence analysis, and code generation.

## Risks

Moving or copying instructions is only safe for values that can be evaluated in the target context without changing semantics. The memoization key includes both value and defining statement because SCEV and PHI interpretation are statement-sensitive. Known-load forwarding relies on zone analysis and can be disabled or aborted by max-operation quotas. Newly created read accesses must use a single concrete array and avoid unsupported indirect base origins.

## Test and Build Signals

Tests should cover profitable scalar forwarding, non-forwardable side-effecting instructions, PHI normalization, known-load forwarding, reloads from arrays, read-only access copying, quota exceedance, and printed statistics. SCoP dumps should show fewer scalar dependences and updated statement instruction lists.
