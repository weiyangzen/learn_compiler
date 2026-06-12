# Research: sources/rust/compiler/rustc_trait_selection/src/errors.rs

## Purpose
This file is the central typed diagnostic catalog for `rustc_trait_selection`. It defines `Diagnostic` and `Subdiagnostic` structs/enums used by trait selection, inference, region checking, opaque type handling, function pointer suggestions, and obligation-cause reporting. Most items are data carriers annotated with `rustc_macros::{Diagnostic, Subdiagnostic}`, while a few implement custom diagnostic construction where labels, notes, or multipart suggestions depend on runtime information.

## Important APIs and Data Structures
- `UnableToConstructConstantValue`, `InherentProjectionNormalizationOverflow`, `ClosureKindMismatch`, `CoroClosureNotFn`, `LifetimeMismatch`, `TraitPlaceholderMismatch`, `TraitImplDiff`, lifetime/outlives diagnostics, and `NonGenericOpaqueTypeParam` are concrete diagnostics emitted from other modules.
- `NegativePositiveConflict` manually implements `Diagnostic` to report conflicting positive and negative impls and cross-crate locations.
- `AdjustSignatureBorrow`, `RegionOriginNote`, `LifetimeMismatchLabels`, `ActualImplExplNotes`, `WhereClauseSuggestions`, `FunctionPointerSuggestion`, `TypeErrorAdditionalDiags`, `ObligationCauseFailureCode`, and `AddPreciseCapturing*` are subdiagnostics attached by higher-level error reporters.
- `impl_trait_overcapture_suggestion` is the main nontrivial function. It builds a multipart `use<...>` capture suggestion for RPIT opaque types, including fallback edits that turn APIT synthetic parameters into named type parameters.
- The file declares `pub(crate) mod note_and_explain`, making region-note helpers available inside the diagnostic layer.

## Control Flow
Most control flow happens during diagnostic construction rather than compiler analysis. Derived diagnostics map fields directly to fluent messages, labels, suggestions, and error codes. Custom implementations create a `Diag`, set message arguments, attach spans or notes depending on whether an impl is local or cross-crate, and return the built diagnostic. `impl_trait_overcapture_suggestion` walks captured generic `DefId`s, partitions lifetimes from type/const parameters, generates fresh parameter names for synthetic APITs, computes where to insert generic parameters and `use<...>` bounds, and returns a subdiagnostic object if enough HIR shape information is available.

## Dependencies
This file depends heavily on `rustc_errors` for diagnostic builders, `rustc_macros` for derive support, HIR nodes and visitors for syntax spans, `rustc_middle::ty` for regions, function signatures, closures, generic args, and trait refs, and `rustc_span` for `Span`, `Symbol`, and keywords. It also imports inference error-reporting helpers such as `ObligationCauseAsDiagArg`, `UnderspecifiedArgKind`, and `Highlighted`.

## Integration Points
Trait selection and inference modules instantiate these diagnostics when converting internal errors into user-facing messages. `opaque_types.rs` emits `NonGenericOpaqueTypeParam`. `traits/auto_trait.rs` emits `UnableToConstructConstantValue`. Error-reporting modules attach subdiagnostics from this file to richer inference, lifetime, and trait mismatch reports. The module also reexports the `note_and_explain` child module for region explanation notes.

## Risks
The file is very span-sensitive: incorrect spans can make suggestions misleading or non-machine-applicable. Multipart suggestions for APIT-to-generic conversion are fragile because they reconstruct text from HIR names and local syntax shape. Many diagnostics encode specific Rust error codes, so changes can affect UI tests and stability expectations. The large set of enum variants also means missing a new predicate or cause shape elsewhere may silently fall back to generic messages.

## Test and Build Signals
Primary validation is compiler UI diagnostics: `.stderr` output, suggestion applicability, fluent message arguments, and error codes. `cargo check`/bootstrap compilation catches field mismatches in derive diagnostics. Relevant runtime signals include successful emission from trait selection, opaque type, lifetime, and inference tests without ICEs or malformed multipart suggestions.
