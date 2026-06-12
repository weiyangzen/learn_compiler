# Research: sources/llvm-project/mlir/examples/standalone/lib/Standalone/StandalonePasses.cpp

## Purpose
Implements the standalone example pass by rewriting function symbols named `bar` to `foo`.

## Important APIs/Data Structures
`StandaloneSwitchBarFooRewriter`, `StandaloneSwitchBarFoo`, `matchAndRewrite`, `runOnOperation`, `RewritePatternSet`, `FrozenRewritePatternSet`, and `applyPatternsGreedily`.

## Control Flow
The pass builds a rewrite pattern set for `func::FuncOp`, freezes it, and applies it greedily to the module. The pattern modifies matching function ops in place when their symbol name is `bar`.

## Dependencies
Depends on MLIR func dialect ops, pattern/rewrite infrastructure, greedy pattern driver, and generated pass base declarations.

## Integration Points
Registered via generated pass registration and called by `standalone-opt` or plugin pass registration.

## Risks
Renaming symbols can invalidate references if call sites are not updated by another mechanism. The pass does not explicitly walk/update symbol uses.

## Test/Build Signals
Running `standalone-switch-bar-foo` should transform `func.func @bar` into `func.func @foo` or signal pass failure if greedy rewriting fails.
