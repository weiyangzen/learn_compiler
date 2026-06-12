# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/diagnostics.rs

## Purpose

This file re-expresses lower-level diagnostics from `hir_def` and `hir_ty` as high-level `hir` diagnostics. The goal is to let `hir` clients consume diagnostics without depending directly on lower-level crates, even though the file comment notes that diagnostics ideally would be expressed in HIR types themselves.

It defines the public diagnostic enum, many diagnostic payload structs, and conversion functions that map body validation, inference, path lowering, type lowering, and solver diagnostics onto syntax pointers and HIR wrapper types.

## Important APIs/Data Structures

- `SpanAst` wraps `ast::Expr`, `ast::Pat`, and `ast::Type` and implements `AstNode`, allowing one span pointer type for diagnostics that can point at any of those syntactic forms.
- `SpanSyntax = InFile<AstPtr<SpanAst>>` is the high-level span type for mixed expression/pattern/type diagnostics.
- The `diagnostics!` macro defines `AnyDiagnostic<'db>` as an enum whose variants hold boxed diagnostic structs and implements `From` for each diagnostic type.
- Diagnostic structs include resolution errors, macro errors, type mismatches, unsafe-operation reports, exhaustiveness diagnostics, cast diagnostics, generic argument diagnostics, trait implementation diagnostics, mutability diagnostics, and solver diagnostics.
- `GenericArgKind` classifies generic parameters as lifetime, type, or const and maps from `GenericParamId`.
- `AnyDiagnostic::body_validation_diagnostic`, `inference_diagnostic`, `solver_diagnostic`, `path_diagnostic`, and `ty_diagnostic` are the central conversion APIs.
- `path_generics_source_to_ast` maps lowering diagnostic source descriptions back to concrete AST nodes.

## Control Flow

Body validation conversion matches each `BodyValidationDiagnostic` variant and tries to recover source syntax from a `BodySourceMap`. It filters out cases where the original syntax no longer has the needed form, such as desugared return expressions or records without field lists.

Inference diagnostic conversion builds local closures for expression, pattern, type, expression-or-pattern, and generic span lookup. It then matches every `InferenceDiagnostic` variant and constructs the corresponding high-level diagnostic. The conversion wraps low-level type values into `crate::Type`, wraps low-level IDs into HIR code-model wrappers, and recovers precise AST pointers for record fields, method generic arguments, paths, and assignments.

Path diagnostics are converted by locating the relevant path segment or associated type binding in an AST path. Return type notation errors are special-cased and reported as `BadRtn`. Generic length, order, lifetime, elision, and default-refers-to-self cases all map lowering metadata back to `GenericArgList`, `NameRef`, `GenericArg`, or `PathSegment` AST pointers.

Solver diagnostics currently handle trait unimplemented errors by converting interned predicates into `TraitPredicate` values with the supplied parameter environment. Type lowering diagnostics recover type syntax and delegate nested path diagnostics when the type is a path type.

## Dependencies

The file depends on `cfg` for inactive code diagnostics, `hir_def` for source maps, expression/pattern IDs, generic parameter IDs, synthetic syntax markers, and AST mapping helpers. It depends on `hir_expand` for file IDs, `InFile`, module paths, and names. It depends on `hir_ty` for inference diagnostics, cast errors, lowering diagnostics, display helpers, body validation diagnostics, unsafety reasons, solver diagnostics, and solver interning.

It also depends on `syntax` AST types, `AstPtr`, `SyntaxNodePtr`, `TextRange`, `match_ast`, and `triomphe::Arc`. Within `hir`, it uses wrappers such as `AssocItem`, `Field`, `Function`, `GenericDef`, `Local`, `Trait`, `Type`, and `Variant`.

## Integration Points

This module is the HIR-facing diagnostics boundary. Type inference and body validation produce lower-level diagnostics; this file attaches them to source locations and HIR code-model objects suitable for IDE features such as error rendering, fixes, navigation, and explanations.

It integrates tightly with `BodySourceMap` and `ExpressionStoreSourceMap` to avoid reporting diagnostics for synthetic or desugared syntax unless a usable source pointer can be recovered. It also uses `DisplayTarget` to stringify const terms for `TypeMustBeKnown`, and `DbInterner` to unwrap solver predicates.

The many `pub use` re-exports expose selected lower-level diagnostic types such as `VariantId`, `GenericArgsProhibitedReason`, `IncorrectGenericsLenKind`, `CaseType`, and `IncorrectCase`.

## Risks

The conversion logic is necessarily lossy. Many branches return `None` if source syntax cannot be recovered or if the syntax shape does not match the diagnostic expectation. Desugared expressions, synthetic type syntax, dummy spans, and macro-expanded code are explicit risk areas.

The file contains several pragmatic or incomplete paths: const terms are converted to strings for `TypeMustBeKnown`, `BadRtn` is inferred from generic argument errors, and there is a FIXME to split trait impl incorrect safety into rustc-like errors. These choices can affect diagnostic precision.

Because this file mirrors many variants from lower-level diagnostic enums, it is sensitive to enum changes in `hir_ty` and `hir_def`. Missing conversions can silently drop diagnostics if not caught by exhaustiveness or tests elsewhere.

## Test/Build Signals

There are no inline tests. The main build signals are exhaustive matches against diagnostic enums and AST type checks. Higher-level diagnostic test suites are expected to validate the user-facing behavior.

Operational signals include whether diagnostics appear at correct source ranges, whether fixes can locate expected syntax nodes, and whether synthetic/desugared diagnostics are suppressed rather than panicking. The `never!` calls around dummy spans and synthetic syntax are debug signals for impossible or unexpected diagnostic origins.
