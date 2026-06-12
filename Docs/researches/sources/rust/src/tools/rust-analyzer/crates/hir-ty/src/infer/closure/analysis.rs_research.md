# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/closure/analysis.rs

## Purpose

This file implements rust-analyzer's closure and coroutine upvar capture analysis inside `InferenceContext`. It determines which outer variables a closure mentions, which projected places must be captured, whether each capture is by shared borrow, unique immutable borrow, mutable borrow, by use/clone, or by value, and what closure kind (`Fn`, `FnMut`, `FnOnce`) follows from those uses. It also writes final minimum capture data, fake reads, closure kind constraints, coroutine-closure by-ref capture types, and tupled upvar types into inference results.

The module is explicitly modeled around Rust closure capture semantics, including edition-2021 precise capture, packed-field restrictions, raw-pointer/union safety truncation, drop-order preservation, move-closure truncation, and async/coroutine-closure capture relationships.

## Important APIs and Data Structures

- `InferenceContext::closure_analyze()` is the top-level pass. It obtains `upvars_mentioned`, walks expression roots, analyzes nested closures, and asserts deferred call resolutions are fully processed.
- `InferenceContext::analyze_closure(...)` is the main driver for one closure/coroutine. It creates an `ExprUseVisitor`, collects raw capture uses through `InferBorrowKind`, processes capture precision and closure kind, computes min captures, writes fake reads, unifies closure kind and tupled upvar types, and resolves deferred calls.
- `UpvarArgs<'db>` abstracts closure, coroutine, and coroutine-closure generic arguments so shared logic can access `tupled_upvars_ty()`.
- `BorrowKind` is the local borrow lattice: `Immutable -> UniqueImmutable -> Mutable`. It converts from HIR/rustc mutability and maps back to a lossy reference mutability for final capture types.
- `InferredCaptureInformation = Vec<(Place, CaptureInfo)>` stores raw and processed candidate captures before they are merged into minimum captures.
- `PlaceAncestryRelation` expresses whether two `Place`s are same, ancestor/descendant, or divergent for min-capture merging.
- `InferBorrowKind` implements `expr_use_visitor::Delegate` and converts expression-use callbacks into capture information and fake reads.
- `CapturedPlace`, `CaptureInfo`, `CaptureSourceStack`, and `UpvarCapture` come from the inference/upvar model and are the persistent representation stored in `self.result.closures_data`.

## Control Flow

`closure_analyze()` asks `upvars_mentioned` for the owner-level upvar map and recursively calls `analyze_closures_in_expr()` for each expression root. Child closures are analyzed before their parent expression is handled, so enclosing closures can see nested closure capture data through `ExprUseVisitor::walk_captures()`.

`analyze_closure()` first classifies the closure expression type as `Closure`, `Coroutine`, or `CoroutineClosure` and skips analysis on type errors. It resolves generic args, initializes `InferBorrowKind`, and runs `ExprUseVisitor::consume_closure_body()` over parameters and body. For coroutine closures, it contains special handling that can force an inner coroutine to `move` if the parent coroutine-closure is `move` and either signature inference or actual upvar consumption requires `FnOnce`. Async fn/closure coroutine bodies also force argument captures by value by recognizing the lowered block of `let` statements.

Raw captures then flow through `process_collected_capture_information()`. This pass applies safety and optimization truncation, infers a minimal closure kind, adjusts for `move` versus non-move capture clauses, and restricts precision for non-`Copy` drop types. The processed captures feed `compute_min_captures()`, which groups by root binding and merges ancestor/descendant places while escalating capture kind and deduplicating source stacks.

If precise capture is disabled for the current edition, the file synthesizes whole-upvar captures for all mentioned upvars and recomputes min captures. Finally, the pass unifies inferred closure kind when needed, computes coroutine-closure `coroutine_captures_by_ref_ty`, unifies final tupled upvar types, stores fake reads, and resolves deferred call resolutions.

## Dependencies

The file depends on HIR expression and pattern definitions from `hir_def`, mutability and ABI types from `rustc_ast_ir` and `rustc_abi`, closure-kind and generic-argument machinery from `rustc_type_ir`, and solver types from `crate::next_solver`. It relies heavily on `InferenceContext` services: expression and binding types, structural resolution, normalization, closure result storage, type equality/subtyping demands, copy checks, resolver scope updates, and target edition.

Its most important local dependency is `closure::analysis::expr_use_visitor`, which supplies `Place`, `PlaceBase`, `Projection`, `ProjectionKind`, `PlaceWithOrigin`, `FakeReadCause`, and expression-use callbacks. It also uses `crate::upvars::{upvars_mentioned, Upvars, UpvarsRef}` as the source of closure-visible outer bindings.

## Integration Points

- Writes `self.result.closures_data[closure_expr_id].min_captures` and `.fake_reads`, which later inference, diagnostics, and lowering stages consume.
- Uses `demand_eqtype()` and `demand_suptype()` to constrain closure kind variables, coroutine kind variables, coroutine-closure by-ref capture helper types, and final tupled upvar types.
- Depends on `ExpressionStore::closure_for_coroutine()` and `ExpressionStore::coroutine_for_closure()` for coroutine-closure parent/child coordination.
- Uses `ExprUseVisitor` as the only source of expression-use events; this file decides how those events affect closure capture kind and precision.
- `enable_precise_capture()` gates RFC 2229-style precision on edition 2021 or later.

## Risks

- Capture precision is intentionally truncated in many cases: raw pointers, unions, packed structs, indexes/subslices, move closures with derefs, non-move closures moving through derefs, shared-reference optimization, and types with destructors. A small ordering change can alter borrow checking, drop order, or closure layout.
- `BorrowKind::UniqueImmutable` is an internal approximation with no direct user syntax. Incorrect escalation to or from it can change whether closures implement `Fn` or `FnMut`.
- Coroutine-closure capture mapping assumes parent captures are prefixes of child captures and asserts if fields are unused or left over. Changes to capture ordering or flattening can break these assumptions.
- Min-capture merging mutates both place precision and source stacks. Bugs here can point diagnostics at the wrong origin or choose a less precise/higher capture mode than necessary.
- `normalize_capture_place()` deliberately records trait errors and may leave original places when normalization fails; downstream users must tolerate unresolved or error-containing types.

## Test/Build Signals

There are no in-file unit tests. Build coverage comes from compiling `hir-ty` and from type inference paths that instantiate closure, coroutine, and coercion analysis. The comments reference sensitive UI-style scenarios around async closures, RFC 2229 precision, packed captures, drop-order preservation, and region/lifetime behavior; regressions would likely appear as changed closure kind, capture tuple type mismatches, borrow-check-like diagnostics, or ICEs in later place projection code. Useful focused validation would include closures that mutate through `&mut`, move/copy/use-cloned captures, nested closures, packed structs, unions/raw pointers, destructor-bearing structs, edition 2018 versus 2021 capture precision, and coroutine-closure parent/child captures.
