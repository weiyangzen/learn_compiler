# Research: sources/rust/compiler/rustc_lint/src/lints.rs

## Purpose

`lints.rs` is the diagnostic payload catalog for `rustc_lint`. It does not walk AST/HIR nodes itself; instead it defines `Diagnostic` and `Subdiagnostic` structs/enums consumed by lint passes, including the passes in this work item. The file centralizes messages, labels, notes, and machine or maybe-applicable suggestions so lint implementations can emit typed diagnostics.

## Important APIs and Data Structures

The main APIs are derive-based `#[derive(Diagnostic)]` and `#[derive(Subdiagnostic)]`, plus manual `Diagnostic` and `Subdiagnostic` impls for cases needing conditional or pluralized output. Subset-relevant types include `ShadowedIntoIterDiag`, `MacroExprFragment2024`, `InvalidReferenceCastingDiag`, `MappingToUnit`, `MultipleSupertraitUpcastable`, Unicode identifier diagnostics, non-format panic diagnostics, naming-style diagnostics, `NoopMethodCallDiag`, `NonLocalDefinitionsDiag`, `AmbiguousNegativeLiteralsDiag`, `RedundantSemicolonsDiag`, `DropTraitConstraintsDiag`, `DropGlue`, and `RefOfMutStatic`.

## Control Flow

Control flow is diagnostic construction. Most types are pure data interpreted by rustc diagnostic derives. Manual impls, such as `NonFmtPanicUnused`, `NonSnakeCaseDiagSub`, `NonLocalDefinitionsDiag`, and `DropTraitConstraintsDiag`, build `Diag` values with conditional notes and suggestions.

## Dependencies

It depends heavily on `rustc_errors`, `rustc_macros`, `rustc_span`, `rustc_middle::ty`, `rustc_hir`, and a few local modules for shared types. `Applicability`, `Span`, `Ident`, `Symbol`, `Ty`, and `TyCtxt` are common fields.

## Integration Points

Every listed lint pass imports payloads from this file and passes them to `emit_span_lint`. This file is the contract between detection code and rendered diagnostics.

## Risks

Changing field names, diagnostic keys, applicability, or span structure can break UI output and tool fixes. Manual diagnostics are especially sensitive to macro spans, pluralization args, and optional suggestions.

## Test/Build Signals

Build failures catch type or derive mismatches. UI-style lint tests are the main signal for message text, labels, notes, and suggestions. The file is marked `ignore-tidy-filelength`, so length alone is not a failure signal.
