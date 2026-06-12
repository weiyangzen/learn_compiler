# Research: sources/llvm-project/mlir/lib/Dialect/Shape/Transforms/RemoveShapeConstraints.cpp

## Purpose
This transform removes runtime Shape dialect constraint checks by rewriting constraint-producing ops to passing witnesses. It is intended for pipelines where shape constraints have already served their purpose or should be erased for later lowering.

## Important APIs/data structures
The file defines two `OpRewritePattern`s: `RemoveCstrBroadcastableOp` for `shape.cstr_broadcastable` and `RemoveCstrEqOp` for `shape.cstr_eq`. Both replace the original witness result with `shape.const_witness true`. `RemoveShapeConstraintsPass` populates these patterns via `populateRemoveShapeConstraintsPatterns` and applies them greedily.

## Control Flow
The generated pass base is included with `GEN_PASS_DEF_REMOVESHAPECONSTRAINTSPASS`. When the pass runs, it creates a `RewritePatternSet`, calls the population helper, and invokes `applyPatternsGreedily` on the current operation. Each matched constraint op is replaced independently with a passing witness.

## Dependencies
The file depends on generated Shape pass declarations, Func ops for pass integration, Shape IR for constraint/witness ops, and greedy pattern rewriting. `DialectConversion.h` is included but the implementation uses greedy rewriting rather than a conversion target.

## Integration Points
This pass integrates with Shape transform pipelines that want to erase constraint semantics before lowering or after validation. The public `populateRemoveShapeConstraintsPatterns` function lets other passes embed the same rewrite set without running the full pass.

## Risks
The transform is semantically weakening: constraints that could fail are replaced with success. It must only be run when the pipeline intentionally discards shape checks. Because it only handles `cstr_broadcastable` and `cstr_eq`, other witness-producing ops such as `cstr_require` are left untouched. The pass ignores the return value of greedy application, which is acceptable for these simple rewrites but means rewrite driver failure would not signal pass failure.

## Test/build signals
Tests should verify that both constraint ops become `shape.const_witness true` and that surrounding `shape.assuming`/`shape.assuming_all` canonicalizations can subsequently simplify. Build signals come from successful generation of `RemoveShapeConstraintsPassBase` and linking with Shape IR and rewrite infrastructure.
