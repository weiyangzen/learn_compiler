# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/defs.rs

## Purpose

This file defines the IDE-facing model for "the thing under an identifier" in rust-analyzer. It wraps HIR definitions, local bindings, builtins, doc-link targets, inline assembly names, operator resolutions, and shorthand syntax cases into a unified `Definition` and classification API used by features such as go-to definition, hover, references, rename, and documentation display.

## Important APIs and Data Structures

- `Definition`: central enum covering macros, fields, tuple fields, modules, crates, functions, ADTs, enum variants, constants, statics, traits, type aliases, impl self types, generic params, locals, labels, derive helpers, builtin types and lifetimes, builtin attrs, tool modules, extern crate declarations, inline assembly register/class placeholders, and inline assembly operands.
- `Definition::canonical_module_path`, `krate`, `module`, `enclosing_definition`, `visibility`, and `name`: query structural context for a definition.
- `Definition::docs` and `docs_with_rangemap`: fetch documentation, including fallbacks for type aliases, builtin primitive docs via `FamousDefs`, self types, builtin attribute templates, and associated items implemented from traits.
- `Definition::label`: builds a display string for hover and UI surfaces, with special formatting for locals, `self`, labels, builtin attributes, derive helpers, and inline assembly placeholders.
- `find_std_module`: helper for finding a module by displayed name in the std crate.
- `IdentClass<'db>`: top-level classification result for syntax nodes or tokens. It can be a declaration-side `NameClass`, reference-side `NameRefClass`, or `OperatorClass`.
- `NameClass<'db>`: classifies `ast::Name` nodes as a definition, a constant reference in pattern position, or a record-pattern shorthand that simultaneously defines a local and refers to a field.
- `NameRefClass<'db>`: classifies `ast::NameRef` nodes as a resolved definition with optional generic substitution, field shorthand with both local and field definitions, or extern-crate shorthand with both declaration and crate.
- `OperatorClass`: represents operators resolved to semantic definitions, including ranges as range structs and overloaded await, prefix, index, try, and binary operators as functions.
- Conversion impls from HIR types and resolution types normalize `PathResolution`, `ModuleDef`, `AssocItem`, `DocLinkDef`, `Variant`, `DefWithBody`, `GenericDef`, `ExpressionStoreOwner`, `InlineAsmOperand`, and selected `Either` wrappers into `Definition`.
- `AsAssocItem` and `AsExternAssocItem` impls allow compatible `Definition` variants to be converted back to HIR associated item abstractions.

## Control Flow

Classification starts from syntax. `IdentClass::classify_node` uses `match_ast!` to dispatch `ast::Name` to `NameClass::classify`, `ast::NameRef` to `NameRefClass::classify`, lifetimes to lifetime classifiers, and operator-bearing syntax nodes to `OperatorClass` resolvers. `classify_token` simply classifies the token parent node.

`NameClass::classify` inspects the parent of an `ast::Name`. Item names are routed through a local `classify_item` helper that maps Rust items to the corresponding HIR definition. Pattern identifiers go through `classify_ident_pat`, which first checks whether a syntactic binding resolves to a constant, then handles record pattern shorthand by returning both the local and field definitions, and otherwise returns a local definition. Rename nodes resolve either use-tree paths or extern crate declarations.

`NameRefClass::classify` handles reference-side special cases before falling back to direct syntax matches. Record expression fields can be ordinary field references or shorthand references involving both a local and a field. Path segments resolve through macro-call handling or `resolve_path_with_subst`. Method calls, field expressions, record pattern fields, record expression fields, associated type arguments, `use<...>` generic args, extern crate declarations, inline assembly register specs, and `offset_of` fields each use targeted semantic resolver methods.

Lifetime classification is split between declarations and references. Declaration lifetimes map lifetime params and labels to `GenericParam` or `Label`; reference lifetimes recognize `'static`, break/continue labels, and lifetime argument or bound positions.

`IdentClass::definitions` converts a classification into one or two concrete definitions and preserves generic substitutions where available. `definitions_no_ops` does the same for name/name-ref classes while deliberately ignoring operator classifications.

## Dependencies

- Heavily depends on `hir` semantic types and traits, including `Semantics`, `ModuleDef`, `PathResolution`, `GenericSubstitution`, `Visibility`, `HirDisplay`, and many definition handles.
- Uses `syntax` AST node types, `SyntaxKind`, `SyntaxNode`, `SyntaxToken`, `AstNode`, and `match_ast!`.
- Uses `crate::documentation::{Documentation, HasDocs}` for documentation retrieval and rangemap preservation.
- Uses `crate::famous_defs::FamousDefs` to locate std primitive documentation modules.
- Uses `crate::RootDatabase` as the concrete semantic database.
- Uses `arrayvec::ArrayVec` because several syntactic forms produce at most two definitions.
- Uses `either::Either` to represent resolver results with variant-specific payloads.
- Uses `span::Edition` for edition-aware display and `stdx::{format_to, impl_from}` for formatting and conversion boilerplate.

## Integration Points

This file is a central bridge between syntax, HIR, and IDE features. Go-to definition and reference search consume `IdentClass`, `NameClass`, `NameRefClass`, and `Definition` to decide what entity an identifier denotes. Hover and documentation features use `Definition::docs`, `docs_with_rangemap`, and `label`. Rename and search-scope logic depend on `name`, `module`, `krate`, `visibility`, and `enclosing_definition`. Operator navigation integrates through `OperatorClass`, allowing language constructs such as `await`, `?`, indexing, binary operators, and ranges to point to resolved trait methods or range structs.

The conversion impls make this type usable at boundaries where other HIR APIs return lower-level resolution enums. `FamousDefs` integration keeps IDE-specific builtin documentation lookup outside core compiler-oriented HIR known-path infrastructure.

## Risks

- The file itself notes that the naming and organization need a rewrite, and `NameRefClass::classify` lacks direct unit tests despite being important. Regressions may be caught only indirectly through higher-level IDE tests.
- Classification depends on precise AST parent shapes. Syntax changes or new Rust constructs can silently return `None` until new cases are added.
- Several syntax forms can denote two definitions, such as field shorthand and extern crate shorthand. Callers that assume a single result can miss rename/reference behavior.
- Documentation fallbacks are subtle: type aliases may show aliased ADT docs with a generated header, impl associated items may borrow trait item docs, and builtin primitive docs require `FamousDefs` and std modules to be present.
- `Definition::visibility`, `module`, and `name` intentionally return `None` for some builtins, tuple fields, locals, labels, and inline assembly placeholders. Callers must treat absence as meaningful rather than an error.
- Inline assembly register/class classification uses a unit payload placeholder, limiting contextual information available to IDE features.
- Edition-aware display and raw identifier trimming in associated type argument resolution are easy to get wrong if new name forms are added.

## Test and Build Signals

There are no local tests in this file. Build coverage comes from `ide-db` and downstream crates that use the public classification APIs. Strong behavioral signals should come from go-to definition, hover, references, rename, and operator navigation tests in rust-analyzer's IDE test suites. Important targeted cases include record field shorthand in expressions and patterns, extern crate shorthand, `None` and other constants in patterns, associated type arguments, lifetime labels and `'static`, builtin attribute docs, primitive type docs with minicore or std, trait impl associated item doc fallback, `offset_of`, inline assembly operands, and overloaded operators.
