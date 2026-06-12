# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/mutability_errors.rs

## Purpose

`mutability_errors.rs` builds diagnostics for attempts to mutate or mutably borrow places that are not mutable. It turns MIR place information into user-facing errors, labels, and structured suggestions such as adding `mut`, changing `&T` to `&mut T`, using `iter_mut`, replacing map indexing with `get_mut`/`insert`/entry APIs, or explaining why closure captures cannot be mutated.

## Important APIs and Data Structures

- `AccessKind` distinguishes `MutableBorrow` from direct `Mutate` errors so diagnostics can use the right verb and borrow span.
- `MirBorrowckCtxt::report_mutability_error` is the central entry point. It classifies the immutable place, constructs the base diagnostic, adds labels/suggestions, and buffers the result.
- `find_assignments` walks MIR to find direct assignments to a local, mainly to discover initializer/RHS spans for suggestions.
- `suggest_map_index_mut_alternatives` recognizes immutable indexing through `HashMap`/`BTreeMap` and suggests `get_mut`, `insert`, or entry API rewrites from HIR expression spans.
- `construct_mut_suggestion_for_local_binding_patterns`, `suggest_make_local_mut`, `suggest_ampmut`, `suggest_ampmut_self`, and `suggest_ref_mut` create span edits for bindings, argument types, `self`, `ref` bindings, and RHS borrow expressions.
- `show_mutating_upvar`, `point_at_binding_outside_closure`, and `expected_fn_found_fn_mut_call` specialize closure-capture and `Fn`/`FnMut` diagnostics.
- `BindingFinder` bridges MIR binding spans back to HIR `let`/parameter nodes for pattern-sensitive suggestions.
- `AmpMutSugg` encodes candidate suggestion shapes: type edit, expression edit, map `get_mut`, or binding-type fallback.

## Control Flow

`report_mutability_error` first describes `the_place_err` by matching MIR projection forms: immutable locals, closure upvar fields, pattern-guard references, static references, dereferences through immutable borrowed content, and unsupported projection forms. It then creates either a "cannot assign" or "cannot borrow as mutable" diagnostic, with special buffering for repeated mutable-borrow errors on the same immutable binding.

After the base diagnostic is created, the same place classification drives targeted advice. Direct immutable locals can get `let mut` or pattern edits. Upvar fields point at captured bindings. Dereferences through immutable references may suggest `iter_mut`, `&mut` type changes, or report missing `DerefMut`/`IndexMut`. Closure capture cases can identify an outside binding and explain when an `Fn` closure was required but mutation makes it `FnMut`.

Suggestion helpers often walk both MIR and HIR. For example, `suggest_make_local_mut` uses MIR local metadata and first-assignment statements, then consults HIR/typeck results to avoid imported/desugared spans, trait-signature edits outside the current crate, externally decided closure argument types, and map/index cases where `&mut` would be wrong.

## Dependencies

The file depends heavily on `rustc_middle::mir` place/local/projection metadata, `rustc_hir` expression and pattern nodes, type information from `rustc_middle::ty`, source spans/snippets from `rustc_span`, diagnostic builders from `rustc_errors`, and trait-selection helpers for checking `Clone`, `IndexMut`, and type obligations. It also uses borrow-checker context helpers such as `describe_any_place`, `borrowed_content_source`, `borrow_spans`, `buffer_error`, `buffer_mut_error`, and `local_names`.

## Integration Points

This is called from borrow-checking paths that detect illegal mutation or mutable borrowing. It integrates MIR borrow facts with HIR/typeck data to produce actionable messages. The diagnostics feed into `session_diagnostics` subdiagnostics, borrowck error constructors, buffered diagnostic emission, closure capture metadata, and language/diagnostic items such as `HashMap`, `BTreeMap`, `Index`, `IndexMut`, and `Clone`.

## Risks

Most risk is in span correctness and cross-representation assumptions. Suggestions may become wrong if MIR assignment spans, HIR parent relationships, closure capture metadata, or desugaring spans change. Map-index rewrites are best-effort and can be semantically delicate around references, cloned keys, and method calls. Trait impl suggestions must avoid changing external trait signatures or closure arguments whose types are fixed by external APIs. The repeated-error buffering path must preserve diagnostic clarity without hiding distinct causes.

## Test and Build Signals

Useful signals include borrowck UI tests for immutable locals, `&mut` reborrow errors, `self` receiver suggestions, `ref` pattern suggestions, trait/impl method argument mutability, for-loop `iter` versus `iter_mut`, map indexing mutation, immutable statics/consts, pattern guards, and closure `Fn`/`FnMut` captures. Build signals are successful compilation of borrowck diagnostics and stable structured suggestions with correct applicability levels.
