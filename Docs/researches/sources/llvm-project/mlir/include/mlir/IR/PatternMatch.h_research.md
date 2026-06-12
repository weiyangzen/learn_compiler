# Research: sources/llvm-project/mlir/include/mlir/IR/PatternMatch.h

## Purpose

`PatternMatch.h` defines MLIR's core C++ pattern and rewrite APIs. It models pattern metadata, rewrite-pattern execution, IR mutation through rewriters/listeners, and containers for native and PDL patterns.

## Important APIs/Data Structures

- `PatternBenefit` stores a static benefit from 0 to 65534 plus an impossible-to-match sentinel.
- `Pattern` stores root matching metadata, generated operation names, benefit, context, bounded-recursion flag, debug name, and debug labels.
- `RewritePattern` is the abstract base for patterns with `matchAndRewrite(Operation *, PatternRewriter &)`.
- `OpRewritePattern<SourceOp>`, `OpInterfaceRewritePattern<SourceOp>`, and `OpTraitRewritePattern<TraitType>` adapt patterns to operation classes, interfaces, and traits.
- `RewriterBase` extends `OpBuilder` with mutation APIs and listener notifications.
- `RewriterBase::Listener`, `ForwardingListener`, and `PatternLoggingListener` observe rewrite lifecycle and IR mutations.
- `IRRewriter` is a standalone rewriter for non-pattern transformations.
- `PatternRewriter` is the pattern-driver-facing rewriter and exposes `canRecoverFromRewriteFailure()`.
- `RewritePatternSet` owns native `RewritePattern` objects and a `PDLPatternModule`.

## Control Flow

Pattern creation flows through `RewritePattern::create<T>()`, which constructs the pattern, optionally calls `initialize()`, and assigns a default debug name. Pattern drivers call `matchAndRewrite`; operation/interface helper patterns cast the root operation before invoking typed overrides.

IR mutation should go through `RewriterBase`. Replacement APIs notify listeners before replacing operation results, then erase the original operation. Erase, inline, split, move, and use-replacement helpers update IR while preserving pattern-driver bookkeeping through notifications and insertion-point handling. In-place mutation is bracketed by `startOpModification` and `finalizeOpModification`, either manually or via `modifyOpInPlace`.

`RewritePatternSet` accumulates patterns with `add`/`addWithLabel`/legacy `insert` methods. It can add pattern classes, existing unique pointers, function-pointer patterns, and PDL modules.

## Dependencies

The header includes MLIR builders and builtin ops, LLVM function extras and type-name support, and `<optional>`. It depends on operation support, diagnostics, blocks, regions, values, and `PDLPatternMatch.h.inc` for optional PDL pattern support.

## Integration Points

- Dialects expose canonicalization patterns through `RewritePatternSet`.
- Pattern drivers consume `Pattern`, `RewritePattern`, `PatternBenefit`, and `RewritePatternSet`.
- Transformation utilities share `RewriterBase` APIs with pattern rewrites.
- Listeners allow greedy drivers, debugging, logging, and external tools to track rewrites.
- `PDLPatternMatch.h.inc` plugs PDL modules into `RewritePatternSet`.

## Risks

- `matchAndRewrite` implementations must mutate IR if and only if they return success; violating this breaks driver assumptions.
- Direct IR mutation outside `RewriterBase` can invalidate driver state and bypass listeners.
- In-place modifications must be finalized or canceled after `startOpModification`.
- Replacement APIs require matching result counts/types.
- Recursive patterns must set bounded recursion only when recursion is actually bounded.
- Pattern root metadata affects driver dispatch; matching "any", interface, or trait roots should be intentional.

## Test/Build Signals

The header is guarded by `MLIR_IR_PATTERNMATCH_H` and includes template APIs that compile through dialect and pass code. Useful tests include native rewrite patterns, listener notification order, replacement/erase/move/inline helpers, in-place modifications, debug labels/names, bounded recursion, function-pointer pattern insertion, and builds with PDL enabled/disabled.
