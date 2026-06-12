# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/closure/analysis/expr_use_visitor.rs

## Purpose

This file defines the expression-use visitor used only for upvar inference. Unlike a plain HIR traversal, it categorizes expressions and patterns into memory places and reports how each place is used: consumed, copied, use-cloned, borrowed, mutated, bound, or fake-read. The closure analysis module supplies a delegate that turns these events into closure capture information.

The visitor mirrors enough of MIR lowering behavior to choose sound closure captures before later lowering/borrow checking. It handles expression adjustments, autoderef/autoref, overloaded deref and index behavior, pattern binding modes, match ergonomics, fake reads for matches and lets, nested closure propagation, record update expressions, inline assembly operands, and deref patterns.

## Important APIs and Data Structures

- `ProjectionKind` describes how a `Place` is reached: `Deref`, `Field`, `Index`, `Subslice`, or `UnwrapUnsafeBinder`.
- `PlaceBase` distinguishes `Rvalue`, `StaticItem`, local bindings, and upvars identified by closure expression and binding id.
- `Projection` stores a projection kind and the type after applying it.
- `Place` stores base type, base, and projections. Its helpers expose final type, type before a projection, and reverse deref types.
- `PlaceWithOrigin` pairs a `Place` with `CaptureSourceStack`s so capture analysis can preserve diagnostic/source provenance while projections are pushed.
- `FakeReadCause` categorizes fake reads for match guards, matched places, guard bindings, lets, and index expressions.
- `Delegate<'db>` is the core callback interface: `consume`, `use_cloned`, `borrow`, `copy`, `mutate`, `bind`, and `fake_read`.
- `ExprUseVisitor<'a, 'b, 'db, D>` owns an `InferenceContext`, current closure expression id, upvar set, and delegate.

## Control Flow

`ExprUseVisitor::consume_closure_body()` starts from closure parameters. Each parameter is treated as an rvalue place, fake-read as a let scrutinee, and walked as a pattern. The body is then consumed with `consume_expr()`.

For expressions, the visitor first categorizes the expression into a `PlaceWithOrigin` with `cat_expr()`, reports a consume or copy depending on `type_is_copy_modulo_regions`, and then walks subexpressions. `walk_expr()` is a large HIR dispatch. It consumes operands for calls, methods, tuples, arrays, control-flow values, casts, ranges, returns, yields, etc.; borrows reference operands; mutates assignment targets and inline assembly outputs; fake-reads match/let scrutinees; and delegates nested closure handling to `walk_captures()`.

`walk_adjustment()` replays recorded type adjustments before expression traversal. Pointer/never adjustments consume the original place, overloaded derefs borrow their receiver, and autorefs call `walk_autoref()`. After each adjustment, categorization advances to the adjusted place or rvalue.

Pattern handling goes through `walk_pat()` and `cat_pattern()`. `cat_pattern()` builds the projected place corresponding to each subpattern, including implicit pattern adjustments, tuple/record fields, tuple struct variants, or-patterns, boxes/references, deref patterns, and slice index/subslice projections. `walk_pat()` then decides whether the place is borrowed for discriminant reads, consumed/copied for by-value bindings, borrowed for by-ref bindings, or mutated for destructuring assignment.

Nested closures are handled by `walk_captures()`: it temporarily removes existing child closure data from inference results, forwards relevant fake reads and captures that refer to variables in the enclosing closure's upvar set, rewrites the `PlaceBase::Upvar` closure id to the enclosing closure, and re-inserts the child data.

## Dependencies

The visitor depends on HIR expression, pattern, statement, record, match arm, and inline assembly structures from `hir_def`. It uses `InferenceContext` for type results, pattern and expression adjustments, binding modes, method/field/variant resolutions, resolver scope updates, structural type resolution, copy/use-cloned checks, deref-pattern borrow mode, and database access.

It consumes adjustment types from the crate root (`Adjust`, `Adjustment`, `AutoBorrow`) and inference helper types such as `ByRef`, `PatAdjustment`, `PatAdjust`, `DerefPatBorrowMode`, `CaptureSourceStack`, and `UpvarCapture`. Type categorization uses `Ty`, `TyKind`, and `StoredTy` from `next_solver`.

## Integration Points

- `closure/analysis.rs` constructs this visitor and supplies `InferBorrowKind` as the delegate.
- Recorded `expr_adjustment()` and `pat_adjustment()` results from prior inference directly affect which places are borrowed or consumed.
- `walk_captures()` reads and rewrites `self.cx.result.closures_data` so parent closure analysis accounts for child closure captures.
- Resolver calls in `cat_expr_unadjusted()` and assignment handling map HIR paths to locals, statics, constants, functions, ADTs, and associated items.
- The visitor intentionally categorizes overloaded deref/index as temporary reference places, aligning capture analysis with call-based lowering.

## Risks

- This file is a semantic approximation of MIR lowering. If it diverges from lowering, closure capture data can be too weak, too strong, or internally inconsistent.
- The comments note intentionally conservative behavior around built-in versus overloaded indexing; this can over-approximate captures but avoids unsound bound-check invalidation patterns.
- Pattern adjustment handling is subtle. Incorrect ordering of implicit derefs, overloaded derefs, and callback invocation can make captures refer to the wrong place.
- Nested closure forwarding must filter locals of the nested closure while preserving captures of the enclosing closure. Mistakes can either miss required parent captures or capture child-only locals.
- `Place` construction depends on type information already being present and non-error. `ErrorGuaranteed` short-circuits many paths, so callers must tolerate missing callbacks after earlier type errors.

## Test/Build Signals

There are no tests in the file. Build validation comes from compiling the closure analysis path and ensuring all HIR variants are handled. Behavioral tests should exercise closure captures through field access, indexing, record update syntax, match guards, let-else, by-ref and by-value patterns, deref patterns, overloaded `Deref`/`Index`, inline assembly operands, nested closures, copy versus non-copy values, and `UseCloned`. Failures would show up as wrong closure capture modes, missing fake reads, incorrect parent closure captures, or later ICEs when capture places do not match expected types.
