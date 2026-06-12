# Research: sources/rust/compiler/rustc_hir_analysis/src/errors.rs

## Purpose
`errors.rs` is the central structured diagnostic catalog for `rustc_hir_analysis`. It defines diagnostic and subdiagnostic data types used by collection, type lowering, impl checking, trait checking, opaque type handling, delegation, ABI validation, and feature-gated analysis paths.

## Important APIs/Data Structures
- The file reexports `precise_captures::*`, exposes `remove_or_use_generic`, and declares `wrong_number_of_generic_args`.
- Most diagnostics derive `Diagnostic` or `Subdiagnostic` from `rustc_macros`, using `#[diag]`, `#[label]`, `#[note]`, `#[help]`, and `#[suggestion]` attributes.
- `MissingGenericParams` manually implements `Diagnostic` to construct pluralized messages, labels, notes, and placeholder suggestions dynamically.
- Associated item diagnostics include `AmbiguousAssocItem`, `AssocKindMismatch`, `AssocItemIsPrivate`, and `AssocItemNotFound` with nested labels/suggestions.
- Generic and impl diagnostics include `UnusedGenericParameter`, `RecursiveGenericParameter`, `UnconstrainedGenericParameter`, orphan-rule diagnostics, inherent impl diagnostics, and trait implementation errors.
- Bound-variable and opaque diagnostics include `CannotCaptureLateBound`, `LateBoundInApit`, `ClosureImplicitHrtb`, `OpaqueCapturesHigherRankedLifetime`, and `UnconstrainedOpaqueType`.
- Delegation diagnostics include `UnsupportedDelegation` and `DelegationSelfTypeNotSpecified`.

## Control Flow
This file itself has little runtime control flow; its types are instantiated and emitted by analysis code elsewhere. Derived diagnostics are declarative: fields become spans, arguments, labels, notes, suggestions, and applicability markers. Enum diagnostics represent multiple message variants under one Rust type.

The main imperative path is `MissingGenericParams::into_diag()`. It builds a `Diag`, determines whether missing parameters are type, const, or mixed generics, formats a list of missing parameter names, optionally suggests placeholder generic arguments when the use site had no generic args, and otherwise labels the missing references. It also adds the explanatory note about defaults referencing `Self`.

## Dependencies
- Uses `rustc_errors` diagnostic builders, pluralization/message macros, error codes, `Applicability`, `MultiSpan`, and emission guarantees.
- Uses `rustc_macros::{Diagnostic, Subdiagnostic}` for generated diagnostic implementations.
- Uses HIR-analysis-facing compiler types such as `Ty`, `Ident`, `Span`, `Symbol`, `Limit`, and `ExternAbi`.
- Diagnostics are consumed by the other listed files: `resolve_bound_vars.rs`, `type_of.rs`, `type_of/opaque.rs`, `delegation.rs`, and `constrained_generic_params.rs` through their emitted error paths.

## Integration Points
- Collection and lowering code instantiate these structs and pass them to `tcx.dcx().emit_err()` or related diagnostic APIs.
- Fluent diagnostic keys and error codes embedded in attributes must match compiler diagnostic infrastructure expectations.
- Subdiagnostic structs plug into parent diagnostics through `#[subdiagnostic]` fields.
- `precise_captures.rs` extends this module with dedicated precise capture errors reexported to callers.
- `remove_or_use_generic.rs` is a helper submodule for adding suggestions to diagnostics rather than a derive-only diagnostic declaration.

## Risks
- Renaming fields used by diagnostic attributes can break generated diagnostics at compile time.
- Changing message keys, labels, or applicability can affect UI test output across many compiler tests.
- Manual diagnostic construction in `MissingGenericParams` must keep pluralization arguments and suggestions synchronized with available snippets.
- Some diagnostics encode semantic assumptions, such as `Self` at parameter index zero, TAIT foreign treatment, or orphan-rule phrasing; changes in analysis logic may require matching wording updates.
- This large shared file has high blast radius: unrelated analysis changes can alter snapshots if diagnostic structs or notes are reused.

## Test/Build Signals
- Rust compiler UI tests are the primary signal, because diagnostics are snapshot-tested for text, spans, notes, helps, and suggestions.
- A normal compiler build catches macro-derived diagnostic field mismatches and invalid attributes.
- Targeted tests should cover associated item resolution, opaque capture errors, late-bound capture errors, unconstrained generics, orphan rules, delegation errors, return type notation, union field validation, and `main` function restrictions.
- Suggestion applicability tests should verify machine-applicable edits remain syntactically valid where promised.
