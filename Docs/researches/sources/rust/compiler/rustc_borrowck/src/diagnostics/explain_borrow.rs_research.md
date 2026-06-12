# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/explain_borrow.rs

## Purpose

This file explains why a borrow remains live at a conflicting MIR location and turns that explanation into user-facing diagnostics. It is focused on non-lexical lifetime "why is this borrow still active?" messages: later uses, later loop-iteration uses, drop-time uses, and free-region constraints that force a borrow to last for a named lifetime.

The implementation bridges MIR region reasoning, HIR span lookup, and diagnostic suggestions. It is not the primary borrow checker; it interprets `BorrowData`, region inference causes, and MIR locations into labels, notes, and suggestions that make borrow errors understandable.

## Important APIs/Data Structures

- `BorrowExplanation<'tcx>` is the core result enum:
  - `UsedLater(Local, LaterUseKind, Span, Option<Span>)`
  - `UsedLaterInLoop(LaterUseKind, Span, Option<Span>)`
  - `UsedLaterWhenDropped { drop_loc, dropped_local, should_note_order }`
  - `MustBeValidFor { category, from_closure, span, region_name, opt_place_desc, path }`
  - `Unexplained`
- `LaterUseKind` classifies the kind of later use: trait-object capture, closure capture, call, fake `let` read, or generic use.
- `BorrowExplanation::add_explanation_to_diagnostic` attaches labels, notes, and suggestions to a `Diag`.
- `MirBorrowckCtxt::explain_why_borrow_contains_point` is the main analysis entry point used by borrow diagnostics.
- `MirBorrowckCtxt::later_use_kind` converts `UseSpans` plus MIR context into a `LaterUseKind`.
- `MirBorrowckCtxt::was_captured_by_trait_object` scans forward through MIR assignments/calls to detect unsizing into a trait object.
- Helper functions include `suggest_rewrite_if_let`, `free_region_constraint_info`, `add_object_lifetime_default_note`, and `add_lifetime_bound_suggestion_to_diagnostic`.

## Control Flow

`explain_why_borrow_contains_point` starts with the borrow region and conflicting `Location`. It asks `regioncx.find_sub_region_live_at` which sub-region is live at that point. If the original borrow region appears to be the live sub-region, it checks for a loop terminator and may re-run the search at the loop backedge to produce a later-iteration explanation.

It then calls `find_use::find` with the selected region and location. A `Cause::LiveVar` becomes a later-use explanation unless the local is considered "boring" under Polonius compatibility filtering. The use span comes from `move_spans` first and falls back to `borrow_spans`; `later_use_kind` decides whether the label should mention closure capture, trait-object capture, call use, fake `let` storage, or a general use. A `Cause::DropVar` becomes a drop-time explanation and may add an order note when two named locals are dropped in reverse-definition order.

If no usable live/drop cause is found, the code attempts a free-region explanation. It converts the borrow region to an error region, calls `best_blame_constraint`, names the outlived free region, describes the borrowed place, and returns `MustBeValidFor` with the blame path. Failure to derive a region or name falls back to `Unexplained`.

`add_explanation_to_diagnostic` later renders the structured explanation. It first tries to label the binding associated with the original borrow span by walking HIR from the MIR body owner. Then it matches the explanation kind and emits targeted labels and suggestions. Later-use cases choose labels from `LaterUseKind`; closure captures may label both the capture-kind span and the captured path span. Drop-time explanations inspect the dropped local type, special-case `for` loop `Option` temporaries, and suggest changes for shortened `if let` temporaries or block-tail temporaries. Free-region explanations highlight the named lifetime, label the constraint span, add placeholder/Sized/Copy notes, explain object lifetime defaults for implicit dyn coercions, and may suggest an opaque type lifetime bound.

`was_captured_by_trait_object` starts at the borrow reserve location, tracks the temporary assigned there, follows simple `Rvalue::Use` copies/moves and call destinations, and returns true if it observes an unsize pointer coercion to `dyn Trait`, `&dyn Trait`, or `Box<dyn Trait>`.

## Dependencies

The file depends on MIR structures such as `Body`, `BorrowData`, `Location`, `Place`, `StatementKind`, `TerminatorKind`, `Rvalue`, `Operand`, `ConstraintCategory`, and `FakeReadCause`. It uses `RegionInferenceContext` behavior through `MirBorrowckCtxt::regioncx`, especially live-region lookup and blame-constraint selection.

It also depends on HIR and span utilities for user-facing diagnostics: `rustc_hir::intravisit::Visitor`, `FindExprBySpan`, source-map snippets, desugaring detection, and local binding lookup. Diagnostic emission uses `rustc_errors::{Diag, EmissionGuarantee, Applicability}` and borrow-checker helpers from sibling modules: `RegionName`, `UseSpans`, and `find_use`.

## Integration Points

This module extends `MirBorrowckCtxt` with explanation routines consumed by conflict and region diagnostics elsewhere in `rustc_borrowck::diagnostics`. It relies on `mod.rs` helpers such as `move_spans`, `borrow_spans`, `describe_place`, `add_placeholder_from_predicate_note`, and `add_sized_or_copy_bound_info`.

It integrates with the region inference layer via `Cause::{LiveVar, DropVar}`, `OutlivesConstraint`, `BlameConstraint`, and `ConstraintDescription`. It integrates with user diagnostics through span labels and suggestions for `if let`, `matches!`, object lifetime defaults, opaque return types, block-tail temporaries, and drop order.

## Risks

The explanations are span-sensitive and can easily produce noisy or overlapping labels. The code has several guards against external macros, overlapping borrow/use spans, desugared temporaries, and closure capture path spans, but changes in MIR lowering or HIR shape can invalidate assumptions.

Loop handling is heuristic: when the live sub-region equals the borrow region, it tries a loop terminator to explain later-iteration uses. Incorrect loop detection would affect diagnostic clarity rather than borrow-checker soundness.

The trait-object capture detector intentionally follows only a narrow set of MIR patterns. It may miss complicated flows or return false when operands are not simple locals. That keeps diagnostics conservative but risks less specific messages.

The file contains edition-specific suggestions for shortened `if let` temporaries and source-snippet rewrites. These suggestions rely on valid spans, no type ascription, and HIR patterns matching the expected form.

## Test/Build Signals

Useful signals are Rust UI tests for borrow-check diagnostics, especially tests covering NLL three-point errors, later use in loops, closure and coroutine captures, trait-object captures, `if let` temporary lifetime changes, block-tail temporary suggestions, object lifetime defaults, opaque type lifetime suggestions, and drop-order notes.

Build failures would likely appear as rustc compiler errors in this module or nearby diagnostic modules. Behavioral regressions would appear as changed stderr in `tests/ui/borrowck`, `tests/ui/nll`, closure/coroutine diagnostic tests, and Edition 2024 temporary lifetime tests.
