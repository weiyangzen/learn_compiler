# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/overflow.rs

## Purpose

This file reports trait-solver and normalization overflows. It builds E0275 diagnostics, suggests increasing the crate recursion limit when appropriate, and supports both fatal overflow reporting and non-aborting overflow diagnostics used from fulfillment error handling.

## Important APIs/Data Structures

- `OverflowCause` distinguishes overflow while deeply normalizing an alias term from overflow while evaluating a trait solver predicate.
- `suggest_new_overflow_limit` doubles the current recursion limit, with `0` becoming `2`, and adds a crate-level `#![recursion_limit = "..."]` help.
- `TypeErrCtxt::report_overflow_error` builds an overflow diagnostic, lets callers mutate it, emits it, and raises fatal.
- `TypeErrCtxt::build_overflow_error` constructs the E0275 diagnostic message for normalization, subtype/coerce assignment, well-formedness, or generic requirement evaluation.
- `report_overflow_obligation`, `report_overflow_obligation_cycle`, and `report_overflow_no_abort` adapt obligation-level overflows to the diagnostic builder.

## Control Flow

`build_overflow_error` resolves inference variables and uses an internal `with_short_path` printer to avoid very long type strings. For `DeeplyNormalize`, it names the alias kind and alias term. For trait-solver predicates, it specializes messages for subtype/coerce predicates, well-formedness predicates, and all other predicates. It appends the recursion-limit suggestion only when requested.

`report_overflow_obligation` upcasts an obligation predicate to `ty::Predicate`, builds a fatal overflow error, and adds obligation-cause notes through `note_obligation_cause_code`. `report_overflow_obligation_cycle` chooses the deepest obligation in the detected cycle and reports it without suggesting a larger recursion limit because a logical cycle is unlikely to be fixed by a limit increase. `report_overflow_no_abort` emits the same diagnostic shape but returns `ErrorGuaranteed` instead of aborting.

## Dependencies

The file depends on `TypeErrCtxt`, `rustc_errors` diagnostic guarantees, `rustc_hir::limit::Limit`, `TyCtxt` crate metadata, predicate and obligation types from `rustc_infer`, type printing through `FmtPrinter`, and `Upcast` to convert obligation payloads to predicates.

## Integration Points

`mod.rs` re-exports this module's public APIs. Fulfillment error reporting uses `report_overflow_no_abort` for ambiguity-with-overflow cases and `report_overflow_obligation_cycle` for cycle errors. Other trait selection paths can call `report_overflow_obligation` or `report_overflow_error` when compilation must halt immediately.

## Risks

Overflow diagnostics must avoid masking unsound or unknown solver results, which is why the fatal paths always abort. Message construction must keep type strings short enough to be readable while preserving enough predicate detail. Suggesting a recursion-limit increase for cycles would be misleading, so preserving the distinction between overflow depth and cycles is important.

## Test/Build Signals

Good signals include UI tests for E0275 trait recursion, normalization overflow, overflow cycles without recursion-limit suggestions, subtype/coerce overflow messages, and long-type truncation. Build failures would likely reflect changes in predicate variants, type printing APIs, `Limit` arithmetic, or obligation upcasting.
