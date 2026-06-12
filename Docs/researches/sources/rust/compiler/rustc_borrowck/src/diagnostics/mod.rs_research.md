# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/mod.rs

## Purpose

This file is the central module for borrow-checker diagnostics. It declares diagnostic submodules, re-exports shared diagnostic types, buffers diagnostics until ordered emission, names and describes MIR places for users, reconstructs spans for moves/borrows/captures, explains captured moves, and provides shared helper data structures used by specialized error modules.

The code is diagnostic infrastructure rather than core borrow checking. Its main job is to convert MIR-level facts into stable, understandable labels, notes, and suggestions.

## Important APIs/Data Structures

- Submodules declared here include `find_all_local_uses`, `find_use`, `outlives_suggestion`, `region_name`, `var_name`, `bound_region_errors`, `conflict_errors`, `explain_borrow`, `move_errors`, `mutability_errors`, `opaque_types`, and `region_errors`.
- Public re-exports include `UniverseInfo`, `ToUniverseInfo`, `IllegalMoveOriginKind`, `MoveError`, `AccessKind`, `OutlivesSuggestionBuilder`, `ErrorConstraintInfo`, `RegionErrorKind`, `RegionErrors`, `RegionName`, `RegionNameSource`, and `CallKind`.
- `BorrowckDiagnosticsBuffer` stores buffered move errors, mutable-borrow errors, and mixed error/non-error diagnostics.
- `BufferedDiag` wraps emitted diagnostics with or without an error guarantee and exposes `sort_span`.
- `DescribePlaceOpt` and `IncludingTupleField` configure how places are rendered.
- `UseSpans<'tcx>` represents diagnostic spans for closure capture, method receiver use, pattern use, or ordinary use.
- `BorrowedContentSource<'tcx>` describes whether borrowed content came through raw pointers, shared/mutable refs, overloaded deref, or overloaded index.
- `CapturedMessageOpt` carries flags used by captured-move explanation.
- `CloneSuggestion` records whether a clone suggestion has already been emitted.

## Control Flow

Diagnostic buffering is handled through `MirBorrowckCtxt` methods. `buffer_error`, `buffer_non_error`, `buffer_move_error`, and `buffer_mut_error` add diagnostics to the buffer. `emit_errors` first transfers deduplicated move and mutability errors into the main buffer, annotates large mutable-borrow groups, sorts everything by `sort_span`, emits in order, and returns any `ErrorGuaranteed`.

Local naming starts with `local_name`, backed by `local_names`. It lazily builds an `IndexVec<Local, Option<Symbol>>` from `body.var_debug_info`, checks for inconsistent names for one local, and ignores compiler-generated names in user-facing descriptions.

Place description flows through `describe_place` and `describe_place_with_options`. The code starts from a named local, walks projections, handles deref/autoderef display, static refs, upvar field projections, downcasts, fields, indices, and slices, and returns `None` for temporaries or macro-origin locals when no useful user name exists. `describe_field` and `describe_field_from_ty` map field indices to struct/enum field names, tuple indices, or closure/coroutine capture names.

Borrowed-content classification in `borrowed_content_source` first traces move-data initializations to detect overloaded deref/index calls. If it cannot find an overloaded operator call, it falls back to the base type and classifies raw pointers, mutable references, shared references, or custom overloaded deref.

Span reconstruction begins with `move_spans` and `borrow_spans`. `move_spans` detects closure/coroutine aggregate captures, fake reads introduced by pattern matching in closures, pattern uses with downcasts, and method or operator calls that consume `self`. `borrow_spans` starts from a temporary assignment and scans following statements, including a possible statement in a drop target, to see whether the temporary is captured by a closure or coroutine.

Closure capture span lookup is centralized in `closure_span`, which maps a MIR closure/coroutine aggregate operand back to HIR closure capture metadata: argument span, closure kind, capture-kind span, and path span.

`explain_captures` adds detailed notes for moves caused by `FnOnce`, operators, method calls, `for` loop `IntoIterator`, `.await`, `Pin<&mut T>` fresh reborrows, clone suggestions, and closure/coroutine capture labels. It returns `CloneSuggestion` so downstream code can avoid duplicate clone suggestions.

## Dependencies

The file depends widely on rustc internals: MIR types from `rustc_middle::mir`, type APIs from `rustc_middle::ty`, HIR nodes and generics from `rustc_hir`, diagnostics from `rustc_errors`, move data from `rustc_mir_dataflow::move_paths`, trait selection helpers from `rustc_trait_selection`, and symbols/spans from `rustc_span`.

It also depends on crate-local diagnostics definitions from `crate::session_diagnostics`, borrow data from `super::borrow_set::BorrowData`, region constraints from `crate::constraints::OutlivesConstraint`, and diagnostic text from `crate::nll::ConstraintDescription`.

## Integration Points

This file is the parent module and shared API surface for borrow-check diagnostics. Specialized modules call its helpers to buffer errors, describe places, derive use spans, detect closure captures, classify borrowed content, and add common lifetime notes. `move_errors.rs` uses `BorrowedContentSource`, `CapturedMessageOpt`, `CloneSuggestion`, `DescribePlaceOpt`, and `UseSpans`. `explain_borrow.rs` uses `UseSpans`, region-name helpers, place description, borrow span reconstruction, and constraint notes.

The emitted diagnostics integrate with the compiler diagnostic context through `Diag` and `EmissionGuarantee`. The module also integrates with HIR type checking and trait selection to produce context-aware suggestions for `FnOnce`, operators, iterator reborrows, clone bounds, `Sized`/`Copy` bounds, and placeholder lifetime limitations.

## Risks

The file is highly coupled to MIR lowering, HIR shape, closure capture metadata, and trait diagnostic APIs. Small changes in how closures, fake reads, method receivers, `for` loops, or destructuring patterns are lowered can change which spans are selected.

Place description is intentionally best-effort. Returning `None` or a less precise description improves safety but can make diagnostics more generic. Returning an over-specific or wrong field/upvar name would be user-visible and confusing.

Diagnostic ordering depends on sort spans and deterministic buffering. The comment on `get_buffered_mut_error` questions whether `swap_remove` is correct, so mutation of buffered errors may have ordering or stability sensitivity.

`has_buffered_diags` currently returns `self.diags_buffer.buffered_diags.is_empty()`, which reads like the inverse of the method name. Callers need to be checked before changing it, because they may already rely on this behavior or the name may be misleading.

Clone and reborrow suggestions depend on shallow trait checks, type erasure/fresh inference variables, and source spans. Incorrect applicability can create poor machine-applicable edits or duplicate suggestions.

## Test/Build Signals

Important signals are borrow-check UI tests across `tests/ui/borrowck`, `tests/ui/nll`, closure/coroutine capture diagnostics, method-call move diagnostics, `FnOnce` diagnostics, overloaded operator diagnostics, iterator/for-loop suggestions, clone suggestions, packed-struct derive notes, and lifetime placeholder diagnostics.

Build signals include changes in MIR visitor APIs, `Place`/`ProjectionElem` variants, HIR closure structures, trait selection APIs, `Diag` APIs, and move-data APIs. Because this file controls diagnostic ordering, stderr diff stability is a major regression signal.
