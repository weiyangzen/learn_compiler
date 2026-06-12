# Research: sources/rust/compiler/rustc_hir_typeck/src/upvar.rs

## Purpose

`upvar.rs` performs closure and coroutine-closure capture analysis during HIR type checking. It determines which outer variables are captured, which projections of those variables are sufficient, and whether each capture is by immutable borrow, unique immutable borrow, mutable borrow, by-value move, or by-use capture. It also infers the closure kind (`Fn`, `FnMut`, or `FnOnce`), records fake reads needed by later borrow checking, computes Rust 2021 RFC 2229 migration diagnostics, and stores final capture data in `TypeckResults`.

The file is responsible for reconciling source-level closure capture clauses (`ref`, `move`, and `use`) with the actual uses observed in the lowered closure body. For editions before precise captures, it can intentionally fall back to whole-variable captures while still running the precise analysis for migration warnings and profiling.

## Important APIs/data structures

- `FnCtxt::closure_analyze` is the entry point for a function body; it walks the body with `InferBorrowKindVisitor`.
- `FnCtxt::analyze_closure` is the central per-closure driver. It builds a closure-local `FnCtxt`, runs expression-use analysis, processes captures, computes minimum captures, constrains closure kind and tupled upvar type variables, and writes closure metadata.
- `InferredCaptureInformation<'tcx>` is a vector of `(Place<'tcx>, ty::CaptureInfo)` produced by expression-use analysis before minimization.
- `InferBorrowKind` implements `expr_use_visitor::Delegate` and converts `consume`, `use_cloned`, `borrow`, `mutate`, and `fake_read` callbacks into capture records.
- `PlaceAncestryRelation` classifies relationships between captured places so overlapping captures can be merged.
- `UpvarMigrationInfo`, `MigrationWarningReason`, `MigrationLintNote`, and `NeededMigration` model RFC 2229 lint output.
- Helper functions such as `restrict_capture_precision`, `restrict_repr_packed_field_ref_capture`, `restrict_precision_for_drop_types`, `adjust_for_move_closure`, and `truncate_capture_for_optimization` enforce safety and precision constraints.

## Control flow

`closure_analyze` visits each closure expression, recursively visits its body, and calls `analyze_closure` after nested bodies have been seen. `analyze_closure` extracts the closure, coroutine, or coroutine-closure type, resolves upvar args, creates a nested type-checking context, and runs `ExprUseVisitor` with `InferBorrowKind`.

The first pass collects raw captures and fake reads. Extra capture records are injected for explicit captures and async function/closure argument lowering cases. Coroutine-closure corner cases may force a `move` capture mode for child coroutines when borrowing from the parent environment would be impossible for `AsyncFnOnce`.

`process_collected_capture_information` applies safety restrictions, optimization truncation, closure-kind escalation, capture-clause adjustments, and drop-type restrictions. `compute_min_captures` then merges related places by root variable, escalating capture info when an ancestor and descendant overlap, and sorts captures by field order to preserve deterministic drop order where possible.

After minimum captures are stored, the file runs Rust 2021 migration analysis when relevant, optionally rewrites to whole-variable captures for pre-2021 behavior, constrains closure kind and tupled-upvar type variables, computes coroutine-closure by-ref capture types, stores fake reads, and records closure size profiling data.

## Dependencies

This module depends heavily on `rustc_middle::hir::place` for `Place`, `PlaceBase`, and projections; `rustc_middle::ty` for closure args, `UpvarCapture`, `CaptureInfo`, closure kind, and type operations; HIR visitors from `rustc_hir::intravisit`; diagnostics and lint infrastructure from `rustc_errors` and `rustc_session::lint`; and the local `expr_use_visitor` delegate protocol.

It also relies on `FnCtxt` services such as `node_ty`, `resolve_vars_if_possible`, `normalize`, `demand_eqtype`, `demand_suptype`, type trait queries, deferred call resolution handling, and access to mutable `typeck_results`.

## Integration points

The primary output is written into `TypeckResults`: `closure_min_captures`, `closure_fake_reads`, `closure_kind_origins`, and optional `closure_size_eval`. `writeback.rs` later resolves these records to remove inference variables before finalizing type-check results.

The analysis consumes places supplied by `expr_use_visitor`; uses HIR lowering conventions for closures, async blocks, async functions, and coroutine closures; feeds closure kind into type variables in `UpvarArgs`; and emits `RUST_2021_INCOMPATIBLE_CLOSURE_CAPTURES` lints. The `RustcCaptureAnalysis` internal attribute turns intermediate capture states into diagnostics for tests.

## Risks

Capture precision is constrained by safety rules around raw pointers, unions, arrays, packed structs, and moving out of `Drop` types. Incorrect truncation can either reject valid programs, accept captures that require unsafe operations, or change closure layout and drop order. The coroutine-closure reborrow logic is especially subtle: the comments note that mistakes should be caught by borrow checking, but they can still create unnecessary user-facing errors.

Migration diagnostics rely on comparing root variables and precise captures for auto traits and drop order. False positives or unstable spans can affect edition migration tests. The minimization algorithm also assumes related captures for a root variable can be merged without retaining both an ancestor and descendant; bugs there can corrupt the closure environment type.

## Test/build signals

The file contains internal test hooks via `#[rustc_capture_analysis]` and emits structured diagnostics used by UI tests. Comments name concrete tests around async closures and RFC 2229 behavior. Build signals include successful type checking of closure-heavy code, absence of inference variables in later writeback, stable `closure_min_captures` ordering, and matching Rust 2021 migration lint output.
