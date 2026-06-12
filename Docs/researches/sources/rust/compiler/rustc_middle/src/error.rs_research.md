# Research: sources/rust/compiler/rustc_middle/src/error.rs

## Purpose

This file declares diagnostic structs and subdiagnostics emitted from `rustc_middle`. It uses rustc's diagnostic derive macros to define typed error payloads for drop-check overflow, file writing failure, opaque type mismatches, recursion limits, const-eval valtree issues, lang item requirements, and incremental compilation internal errors.

## Important APIs and Data Structures

- `DropCheckOverflow<'tcx>`: E0320 diagnostic for overflow while adding drop-check rules.
- `FailedWritingFile<'a>`: reports path and `io::Error`.
- `OpaqueHiddenTypeMismatch<'tcx>` with `TypeMismatchReason`: reports conflicting hidden types for opaque type uses.
- `RecursionLimitReached<'tcx>` and `RecursionLimitReachedSizeSkeleton<'tcx>`: include suggested recursion limits.
- `ConstEvalNonIntError`, `StrictCoherenceNeedsNegativeCoherence`, `RequiresLangItem`, `ConstNotUsedTraitAlias`, `ErroneousConstant`.
- `TypeLengthLimit<'tcx>`: reports type-length-limit overflow for an `Instance`.
- `MaxNumNodesInValtree` and `InvalidConstInValtree`: const pattern/valtree diagnostics.
- `Reentrant` and `IncrementCompilation`: internal diagnostics for incremental verification failures.

## Control Flow

There is no local runtime algorithm. Callers construct these structs with spans and contextual fields, then pass them to rustc's diagnostic context. The derive macros use attributes like `#[diag]`, `#[primary_span]`, `#[label]`, `#[note]`, `#[help]`, and `#[subdiagnostic]` to generate emission logic.

## Dependencies

The file depends on `rustc_errors` diagnostic codes and derive traits, `rustc_macros::{Diagnostic, Subdiagnostic}`, `Span`, `Symbol`, `Path`, `io::Error`, and middle-layer type representations `Ty<'tcx>` and `Instance<'tcx>`.

## Integration Points

Compiler logic in type checking, const evaluation, drop checking, lang item lookup, and incremental verification imports these typed diagnostics. The generated diagnostics integrate with localization/message infrastructure through `#[diag(...)]` keys and error codes.

## Risks

Diagnostic field names are interpolated into messages, so renaming fields or changing types can break diagnostic generation. Incorrect primary spans or subdiagnostic selection can degrade user-facing error quality. The `FailedWritingFile` message appears to include a trailing escaped quote in the diagnostic string, which should be intentional or reviewed if diagnostics change.

## Test and Build Signals

Build success validates derive macro expansion and diagnostic field references. UI tests are the main behavioral signal because they check emitted messages, spans, labels, help text, and error codes. Incremental verification tests cover `IncrementCompilation` and `Reentrant`.
