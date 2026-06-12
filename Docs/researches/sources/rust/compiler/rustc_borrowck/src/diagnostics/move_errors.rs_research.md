# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/move_errors.rs

## Purpose

This file reports illegal move-origin errors found by borrow checking. It handles attempts to move out of borrowed content, from the interior of `Drop` types, and from slice/array interiors. It also groups pattern-related move errors, builds targeted diagnostics for closure/coroutine captures, and emits suggestions such as borrowing patterns, removing dereferences, cloning, or changing closure bounds.

## Important APIs/Data Structures

- `IllegalMoveOriginKind<'tcx>` classifies why a move origin is illegal:
  - `BorrowedContent { target_place }`
  - `InteriorOfTypeWithDestructor { container_ty }`
  - `InteriorOfSliceOrArray { ty, is_index }`
- `MoveError<'tcx>` stores the illegal `place`, `location`, and `kind`; `MoveError::new` constructs it.
- `GroupedMoveError<'tcx>` groups raw move errors into:
  - `MovesFromPlace`
  - `MovesFromValue`
  - `OtherIllegalMove`
- Main methods on `MirBorrowckCtxt` include `report_move_errors`, `group_move_errors`, `append_to_grouped_errors`, `append_binding_error`, `report`, `report_cannot_move_from_borrowed_content`, `report_closure_move_error`, `add_move_hints`, `add_borrow_suggestions`, `add_move_error_suggestions`, and `add_move_error_details`.
- `BindingFinder` is an internal HIR visitor used by `add_move_error_suggestions` to decide whether to suggest `ref` on bindings or removal of an existing `&`/`&mut` pattern.

## Control Flow

`report_move_errors` takes all accumulated `self.move_errors`, groups them, and reports each group. Grouping is important for pattern destructuring: many MIR moves can represent one user-level pattern. `append_to_grouped_errors` detects assignments of `Operand::Move` into user bindings with `LocalInfo::User(BindingForm::Var(...))`. If the binding came from a match pattern, it delegates to `append_binding_error`; otherwise it creates `OtherIllegalMove` with spans from `move_spans`.

`append_binding_error` compares the matched place and moved-from place against move-data reverse lookup. If the parent place cannot be moved from, it groups by match span as `MovesFromPlace`. If the pattern is moving from a value subpath, it groups by parent `MovePathIndex` as `MovesFromValue`. This prevents one destructuring pattern from producing many duplicate diagnostics.

`report` selects the primary span and optional `UseSpans`, skips bogus borrow-check move errors when an incoherent `Copy` implementation is already the real problem, creates the base diagnostic according to `IllegalMoveOriginKind`, adds hints, and buffers the error for ordered emission.

Borrowed-content reporting first checks for special cases: pattern guards cannot move bound variables, statics get a static-specific description, arrays/slices use the noncopy interior message, and captured variables in `Fn`/`FnMut` closures get closure-specific diagnostics. Otherwise it classifies the deref base using `borrowed_content_source`, describes the place/enum variant when possible, and emits a "cannot move out of ..." diagnostic. If use spans are available, `explain_captures` adds closure/method-call details and may emit a clone suggestion.

`report_closure_move_error` verifies the closure kind is `Fn` or `FnMut`, labels the captured outer variable and closure span, and explains that `Fn`/`FnMut` closures must be callable multiple times while `FnOnce` may consume captures. `get_closure_bound_clause_span` and `closure_clause_kind` find the where-bound that forced the closure to be `Fn`/`FnMut` or async equivalents.

`add_move_hints` branches by grouped error kind. For `MovesFromPlace`, it suggests borrowing or removing dereferences and labels non-`Copy` types. For `MovesFromValue`, it suggests changing bindings to borrow and labels moved bindings. For ordinary illegal moves, it handles clone suggestions, custom-deref UFCS clone suggestions, captured upvar span adjustment, capture argument labels, and packed-struct derive notes.

`add_move_error_suggestions` walks HIR patterns with `BindingFinder`. It tracks the pattern being diagnosed, enclosing ref patterns, type adjustments, bindings that should not be changed, and synthetic destructuring-assignment bindings. It then emits machine-applicable suggestions either to remove a safe enclosing `&`/`&mut` pattern or to insert `ref ` before a binding.

## Dependencies

The file depends on MIR types and local metadata from `rustc_middle::mir`, type information from `rustc_middle::ty`, HIR traversal from `rustc_hir::intravisit::Visitor`, move paths from `rustc_mir_dataflow::move_paths`, diagnostics from `rustc_errors`, spans and macro expansion metadata from `rustc_span`, and trait queries from `rustc_trait_selection::infer::InferCtxtExt`.

It depends heavily on parent diagnostics helpers from `crate::diagnostics`: `BorrowedContentSource`, `CapturedMessageOpt`, `CloneSuggestion`, `DescribePlaceOpt`, and `UseSpans`. It also uses `crate::prefixes::PrefixSet`, `MirBorrowckCtxt` methods such as `move_spans`, `describe_place`, `borrowed_content_source`, `explain_captures`, `suggest_cloning`, and base diagnostic constructors such as `cannot_move_out_of`.

## Integration Points

Move errors are accumulated elsewhere in borrow checking as `MoveError` values and consumed here by `MirBorrowckCtxt::report_move_errors`. The resulting diagnostics are buffered through the shared diagnostics buffer in `mod.rs` and emitted later in source order.

The file integrates with MIR move data to group errors by move path, HIR pattern metadata to identify user bindings and match spans, closure capture metadata to report captured variable moves, and trait predicates to locate closure bounds. It also integrates with source-map snippets for suggestions that remove `*`, insert `&`, insert `ref`, or clone values before `move` closures.

## Risks

Grouping relies on MIR assignments, `LocalInfo::User`, match-place metadata, and move-path reverse lookup matching expected desugarings. Changes to pattern lowering or destructuring assignment could produce under-grouped or mis-grouped diagnostics.

Suggestion code is highly span-sensitive. Removing a dereference, inserting `&`, removing a ref pattern, or inserting `ref` can be wrong if HIR adjustments, raw pointers, nested dereferences, destructuring assignment, or macro-generated spans are not accounted for. The code contains many guards for these cases.

Closure diagnostics depend on closure kind inference and where-bound matching. Async closure handling is more constrained: it only emits some help when it can find a valid bound span.

Clone suggestions must distinguish built-in deref from overloaded deref. A simple `.clone()` can clone the wrapper instead of the inner value, so the file emits UFCS clone suggestions in specific custom-deref cases. Mistakes here are user-visible and may produce misleading fixes.

`has_ambiguous_copy` suppresses move errors when the type may implement `Copy` but coherence failed. This avoids bogus borrow-check diagnostics but depends on trait query behavior and coherent-trait error propagation.

## Test/Build Signals

Relevant test signals are UI tests for `E0507` and related illegal move diagnostics: moving out of borrowed content, statics, pattern guards, arrays/slices, `Drop` type fields, match/destructuring patterns, destructuring assignment, closure and async closure captures, `Fn`/`FnMut` versus `FnOnce`, overloaded deref clone suggestions, move closures, packed struct derive, and raw pointer dereference suggestions.

Build signals include changes in MIR `LocalInfo`, `BindingForm`, `VarBindingForm`, `ProjectionElem`, move-path APIs, HIR pattern APIs, closure/coroutine type APIs, trait predicate APIs, and diagnostic subdiagnostic definitions in `session_diagnostics`.
