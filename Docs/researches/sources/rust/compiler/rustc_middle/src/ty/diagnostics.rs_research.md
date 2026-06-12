# Research: sources/rust/compiler/rustc_middle/src/ty/diagnostics.rs

## Purpose
This file contains diagnostic-facing helpers for type values. It decides which types and constants are suitable for suggestions, formats type-like values as diagnostic arguments, and constructs span suggestions for constraining generic parameters.

## Important APIs/Data Structures
- `IntoDiagArg` implementations for `Ty<'_>` and `Instance<'_>` render short strings through the current `TyCtxt`.
- `Ty::is_primitive_ty`, `Ty::is_simple_ty`, and `Ty::is_simple_text` classify types for concise error messages.
- `IsSuggestable<'tcx>` abstracts suggestion safety over foldable/visitable type structures.
- `suggest_arbitrary_trait_bound`, `suggest_constraining_type_param`, and `suggest_constraining_type_params` build generic bound suggestions.
- `TraitObjectVisitor` records HIR trait-object/opaque types that may need lifetime suggestions.
- `IsSuggestableVisitor` rejects unsuggestable inference, bound, placeholder, closure, coroutine, error, and problematic alias forms.
- `MakeSuggestableFolder` optionally rewrites unsuggestable types to a placeholder or converts function definitions to function pointers.

## Control Flow
Diagnostic argument conversion enters TLS, lifts the value to the active context, and asks the printer for a short namespace-aware string. Suggestion filtering traverses a type structure and breaks on forms that would render misleading text. Constraint suggestions group requested bounds by parameter name, filter unstable traits unless nightly is active, detect existing bounds, handle `Sized` specially by suggesting removal or replacement of `?Sized`, and then choose among inline generic bounds, existing where clauses, new where clauses, colon spans, or multipart suggestions. Final suggestions discard derive-expansion spans.

## Dependencies
This file depends on `rustc_errors` for diagnostics and applicability, HIR generics and visitor APIs, span utilities, definition kinds and language items, and type folding/visiting traits from `crate::ty`. It also uses `FxIndexMap` to preserve grouped suggestion order.

## Integration Points
Type checking, trait selection, borrow checking, and other diagnostics can call these helpers when they need stable rendered types or generic-bound edit suggestions. The file relies on HIR `Generics` span helper methods, stability queries, lang item queries, type printers, and `TyCtxt` item-name/def-kind APIs.

## Risks
The span logic is delicate: adding a bound in the wrong location can produce invalid code or incorrect machine-applicable suggestions. Suggestability decisions intentionally reject some values to avoid poor diagnostics, so loosening them can expose compiler internals. The code uses string checks for synthetic `impl Trait` parameters, which is pragmatic but fragile. Stability filtering must avoid suggesting unstable traits on stable builds.

## Test/Build Signals
UI diagnostic tests are the key signal, especially generic-bound suggestions, `Sized`/`?Sized` errors, opaque type messages, long type rendering, and derive-expansion cases. Build failures usually indicate changes in HIR span APIs, diagnostic APIs, or type-kind variants.
