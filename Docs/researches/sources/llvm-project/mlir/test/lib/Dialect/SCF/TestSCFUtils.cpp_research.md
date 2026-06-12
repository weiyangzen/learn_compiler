# Research: sources/llvm-project/mlir/test/lib/Dialect/SCF/TestSCFUtils.cpp

## Purpose
Collects SCF utility test passes for for-loop yield replacement, if-op utilities, and loop pipelining patterns.

## Important APIs/Data Structures
- Passes include `TestSCFForUtilsPass`, `TestSCFIfUtilsPass`, and `TestSCFPipeliningPass`.
- Options include `test-replace-with-new-yields`, `annotate-pipeline`, and `no-epilogue-peeling`.
- Uses `populateSCFLoopPipeliningPatterns` and SCF utility builders/rewriters.

## Control Flow
Each pass targets a different SCF utility: for-loop replacement tests rewrite yields/results, if-op tests manipulate conditional regions, and pipelining builds a pattern set then applies it greedily with annotation/peeling options.

## Dependencies
- Arith, Func, MemRef, SCF dialects; SCF transform patterns and utils; IR builders; Pass support; greedy rewrite driver.

## Integration Points
- Registered by `registerTestSCFUtilsPass()`.
- A single registration function exposes multiple SCF utility test hooks.

## Risks
- Utility tests mutate region structure and can invalidate assumptions about yielded values if not kept in sync.
- Pipelining options materially affect generated prologue/epilogue IR.

## Test/Build Signals
Test signals include rewritten `scf.for`/`scf.if` structures and pipelined loops with optional annotations.
