# Research: sources/rust/compiler/rustc_resolve/src/errors.rs

## Purpose

`errors.rs` declares the typed diagnostics and subdiagnostics used by `rustc_resolve`. It is primarily a catalog of `#[derive(Diagnostic)]` and `#[derive(Subdiagnostic)]` structs/enums that encode resolver error messages, labels, notes, helps, suggestions, lint diagnostics, and diagnostic error codes. The executable diagnostic logic mostly lives in `diagnostics.rs`; this file defines the strongly typed payloads that logic instantiates.

## Important APIs and Data Structures

The file imports `rustc_errors` diagnostic traits and primitives, `rustc_macros::{Diagnostic, Subdiagnostic}`, span and symbol types, and resolver-specific `Res` and `PatternSource`.

Major diagnostic families include:

- Generic parameter and `Self` misuse diagnostics such as `GenericParamsFromOuterItem`, `ForwardDeclaredGenericParam`, `SelfInGenericParamDefault`, and anonymous const/enum discriminant parameter diagnostics.
- Trait implementation mismatch diagnostics such as `MethodNotMemberOfTrait`, `TypeNotMemberOfTrait`, `ConstNotMemberOfTrait`, `TraitImplDuplicate`, and `TraitImplMismatch`.
- Pattern and label diagnostics such as `VariableBoundWithDifferentMode`, `VariableIsNotBoundInAllPatterns`, `PatternBindingTypo`, `UndeclaredLabel`, and `UnreachableLabel`.
- Visibility and privacy diagnostics such as `Relative2018`, `AncestorOnly`, `ExpectedModuleFound`, `IsPrivate`, `ImportIdent`, `ConstructorPrivateIfAnyFieldPrivate`, and reexport-private diagnostics.
- Macro diagnostics such as `MacroExpectedFound`, `ProcMacroSameCrate`, `CannotDetermineMacroResolution`, `MacroRulesNot`, `ConsiderAddingADerive`, `ImportedMacroNotFound`, `OutOfScopeMacroCalls`, and macro-use lints.
- Import diagnostics such as `NameDefinedMultipleTime`, `ChangeImportBinding`, `RemoveUnnecessaryImport`, `UnnamedImport`, `RedundantImport`, `UnusedImports`, `AmbiguousGlobReexports`, and `HiddenGlobReexports`.
- Lifetime diagnostics such as `ElidedAnonymousLifetimeReportError`, `ImplicitElidedLifetimeNotAllowedHere`, `AssociatedConstElidedLifetime`, `UnusedLifetime`, and `SingleUseLifetime`.

Many structs contain `#[primary_span]`, `#[label]`, `#[note]`, `#[help]`, `#[suggestion]`, `#[multipart_suggestion]`, and `#[subdiagnostic]` fields. Applicability is encoded either as a literal in the attribute or as a field marked `#[applicability]`.

Two diagnostics are implemented manually:

- `FoundItemConfigureOut` implements `Subdiagnostic` to build a `MultiSpan` note for items removed by `cfg` or gated behind a feature.
- `Ambiguity` implements `Diagnostic` manually because it builds dynamic primary messages, optional error code `E0659`, notes, and help lists that are not a simple derive shape.

## Control Flow

For derived diagnostics, control flow is declarative. The `rustc_macros` derives generate implementations that turn the struct or enum fields into a `Diag`, using attribute metadata to attach spans, labels, notes, suggestions, and error codes. `diagnostics.rs` decides which struct to instantiate and fills in context-sensitive fields.

Subdiagnostic enums branch by variant. For example, generic-parameter labels distinguish `Self` type parameters, `Self` aliases, type parameters, and const parameters; reexport suggestions distinguish direct import from import through a reexport; redundant import notes distinguish imported, defined, prelude-imported, and prelude-defined cases.

`FoundItemConfigureOut::add_to_diag` builds a note with the found item's span plus either a feature-gate label or generic cfg-gate label. `Ambiguity::into_diag` creates a base diagnostic at the requested level, optionally assigns `E0659`, sets either the ambiguous-visibility or ambiguous-name primary message, and appends notes and help from both conflicting bindings.

## Dependencies

The file depends on `rustc_errors` for diagnostic construction, guarantee typing, span aggregation, applicability, message formatting, and diagnostic argument conversion. `rustc_macros` provides the derive machinery. `rustc_span` supplies `Span`, `Ident`, `Symbol`, and `Spanned`. Resolver-local dependencies are intentionally small: `Res` is formatted in messages, and `PatternSource` appears in binding-shadowing diagnostics.

The message attributes refer to diagnostic translation keys or literal messages, error codes from `rustc_errors::codes`, and plural/select syntax for parameterized messages.

## Integration Points

`diagnostics.rs` is the primary consumer. It imports this module as both `errors` and `errs`, constructs these diagnostic payloads, and attaches them to `Diag` values through `create_err`, `subdiagnostic`, lint-buffer closures, or manual emission paths.

Other resolver modules can also instantiate these types for lints or errors when they already have all required spans and symbols. The types form the contract between resolver logic and the compiler diagnostics infrastructure: field names and attributes must match what the derive macros and message formatting expect.

Some diagnostics are designed for lints rather than hard errors, such as unused extern crates, unused macro definitions/rules, redundant imports, unnecessary qualifications, ambiguous glob reexports, hidden glob reexports, and path-clarity lints. The same typed diagnostic style supports both lint-buffer emission and immediate errors.

## Risks

The largest risk is mismatch between diagnostic data and derive attributes. Missing required fields, wrong span annotations, invalid suggestion applicability, or malformed fluent/select syntax can break compilation or produce poor diagnostics. Because many suggestions are machine-applicable or tool-only, incorrect spans can lead to bad automatic fixes.

Message stability is important for UI tests. Renaming fields, changing wording, or changing labels can update many snapshots. Manual implementations such as `Ambiguity` and `FoundItemConfigureOut` are more flexible but bypass some derive consistency checks, so their formatting logic needs direct test coverage.

Several diagnostics carry borrowed strings or resolver values with lifetimes (`'a`), so constructors in `diagnostics.rs` must ensure referenced strings live long enough for diagnostic creation. Diagnostics using `Res`, `PatternSource`, or `DiagArgValue` also rely on those types implementing the expected formatting traits.

## Test and Build Signals

Build validation comes from the diagnostic derive macros successfully expanding and type-checking every annotated struct and enum. This catches missing fields, invalid diagnostic attributes, and trait-bound issues.

Behavioral validation is mostly through compiler UI tests that compare exact diagnostics for name resolution, imports, privacy, macro resolution, pattern errors, labels, lifetimes, generic parameters, and edition lints. Tests should also cover multipart suggestions and machine-applicable edits because this file declares their applicability and edit text.
