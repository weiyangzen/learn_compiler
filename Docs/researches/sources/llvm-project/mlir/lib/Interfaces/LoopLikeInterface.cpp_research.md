# Research: sources/llvm-project/mlir/lib/Interfaces/LoopLikeInterface.cpp

## Purpose
This file implements loop-like operation interface verification and a utility to determine whether a block is inside a loop.

## Important APIs/data structures
`LoopLikeOpInterface::blockIsInLoop` detects loop containment through loop-like parents, function boundaries, parent blocks, and CFG cycles. `detail::verifyLoopLikeOpInterface` checks init operands, region iter args, yielded values, loop results, and induction variable types.

## Control Flow
`blockIsInLoop` first checks structural loop-like ancestors, then recursively checks containing blocks for non-function parents, then performs DFS over block successors to see whether the starting block is reachable from itself. Verification compares counts, optionally skips type checks if `RegionBranchOpInterface` already handles compatibility, then checks induction variable types through the interface hook.

## Dependencies
It depends on `LoopLikeInterface.h`, `ControlFlowInterfaces.h`, `FunctionInterfaces.h`, and generated loop-like interface definitions.

## Integration Points
SCF and other loop dialects use this interface to expose loop semantics to transformations. The verifier coordinates with `RegionBranchOpInterface` to avoid duplicate or conflicting type compatibility checks.

## Risks
CFG cycle detection can be conservative for unusual control flow. Count and type consistency are structural assumptions used by loop transformations; broken implementations of accessors can make verifier diagnostics misleading.

## Test/build signals
Signals include loop verifier tests for mismatched iter/yield/result arity, invalid induction types, and block-in-loop utility tests. Build target is `MLIRLoopLikeInterface`.
