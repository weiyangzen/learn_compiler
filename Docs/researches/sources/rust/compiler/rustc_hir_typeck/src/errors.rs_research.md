# Research: sources/rust/compiler/rustc_hir_typeck/src/errors.rs

## Purpose

`errors.rs` is the structured diagnostic catalog for `rustc_hir_typeck`. It defines diagnostic and subdiagnostic data types, custom diagnostic builders, suggestion payloads, and a small helper diagnostic function used by type checking. Most entries are declarative `#[derive(Diagnostic)]` or `#[derive(Subdiagnostic)]` types that centralize error messages, labels, notes, suggestions, error codes, and applicability.

## Important APIs/Data Structures

- Structured diagnostics cover closure/control-flow errors, casts, field access, function calls, pattern restrictions, unsafe/naked function restrictions, variadic calls, ABI restrictions, never fallback, strict provenance, and type mismatch suggestions.
- `ReturnLikeStatementKind` implements `IntoDiagArg` so return-like statements can be formatted as diagnostic arguments.
- `SuggestAnnotation` and `SuggestAnnotations` build multipart suggestions for explicitly annotating `()` to avoid never-type fallback changes.
- `TypeMismatchFruTypo`, `RemoveSemiForCoerce`, `BreakNonLoop`, `CastUnknownPointerSub`, and `NakedFunctionsAsmBlock` implement custom `Subdiagnostic` or `Diagnostic` behavior when derive attributes are not enough.
- `HelpUseLatestEdition::new` selects Cargo-specific or standalone edition guidance using `LATEST_STABLE_EDITION` and session invocation mode.
- `SuggestBoxingForReturnImplTrait` provides the subdiagnostics used by coercion failures involving return-position `impl Trait`.
- `maybe_emit_plus_equals_diagnostic` detects `+=` mistakenly used inside a let-chain and returns a constructed diagnostic.

## Control Flow

Most diagnostics have no runtime control flow beyond construction by other type-checking modules and expansion by the diagnostic derive macros. Fields annotated with `#[primary_span]`, `#[label]`, `#[note]`, `#[help]`, `#[suggestion]`, and `#[subdiagnostic]` determine how the diagnostic is emitted.

Custom implementations add conditional behavior. `SuggestAnnotations::add_to_diag` converts each annotation variant into multipart suggestion pieces and emits one machine-applicable suggestion if any pieces exist. `TypeMismatchFruTypo::add_to_diag` chooses between a single-span note and a labeled multispan note depending on whether the expression and `..` span are adjacent, then suggests inserting a comma.

`BreakNonLoop::into_diag` builds E0571 manually, labels the invalid value-bearing break, suggests removing the value, and optionally suggests an available loop label unless that would duplicate an existing unresolved-label error. `CastUnknownPointerSub::add_to_diag` emits different labels/notes for casts to or from unknown pointer kinds. `NakedFunctionsAsmBlock::into_diag` labels multiple `naked_asm!` invocations and non-asm statements.

`maybe_emit_plus_equals_diagnostic` inspects an assignment operator and the lhs HIR shape. If it finds `+=` applied to a let-chain-like binary `&&` expression with a local RHS, it constructs an error, labels the let-chain and operator, suggests `==`, and returns `Err`; otherwise it returns `Ok(())`.

## Dependencies

The file depends on `rustc_errors` diagnostic traits, diagnostic builder types, error codes, applicability, multispans, and diagnostic argument conversions. It uses `rustc_macros::{Diagnostic, Subdiagnostic}` for derive-based diagnostics.

It also imports HIR expression and path types, AST assignment operators and labels, ABI and edition types, `Ty<'tcx>`, spans, symbols, and `FnCtxt` for `maybe_emit_plus_equals_diagnostic`.

## Integration Points

Other `rustc_hir_typeck` modules construct these types instead of manually assembling diagnostics. For example, coercion logic uses `SuggestBoxingForReturnImplTrait`; demand and cast/type-checking paths use conversion, cast, semicolon, field, callable, control-flow, and provenance diagnostics.

The derive annotations link Rust data fields to Fluent diagnostic messages and compiler error codes. Suggestions include applicability levels, so rustfix and UI tests depend on these definitions.

The file also bridges local diagnostic logic with global session context through `HelpUseLatestEdition::new`, which changes help text based on whether the compiler was invoked by Cargo.

## Risks

Many types encode exact diagnostic codes, spans, labels, and suggestion applicability. Small changes can break UI test snapshots or rustfix behavior even if type-checking logic is unchanged.

Custom diagnostic implementations contain source-shape assumptions, especially `BreakNonLoop` and `maybe_emit_plus_equals_diagnostic`. Incorrect shape matching can duplicate errors, suppress useful diagnostics, or offer invalid suggestions.

Some diagnostics include long teach notes or external documentation links. Changes to those messages need coordination with expected stderr output and user-facing documentation standards.

## Test/Build Signals

Primary signals are UI diagnostic tests and rustfix tests covering error codes E0040, E0054, E0062, E0069, E0267, E0268, E0436, E0529, E0571, E0572, E0590, E0599, E0603, E0606, E0607, E0614, E0617, E0618, E0627, E0639, E0641, E0695, E0696, E0745, E0787, E0797, E0804, and related warnings/lints.

Build signals should also include diagnostics emitted from coercion, demand, cast checking, naked functions, inline assembly, variadic calls, strict provenance, and never-type fallback, because those modules instantiate the data types defined here.
