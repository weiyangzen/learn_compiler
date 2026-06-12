# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/path_transform.rs

## Purpose
This file rewrites copied AST fragments so paths, lifetimes, type parameters, and const parameters remain valid in a new semantic scope. It is used by IDE code generation where source code from a trait, function, impl, or ADT is pasted into another context.

## Important APIs/data structures
`PathTransform` stores optional `hir::GenericDef`, syntactic substitutions, target scope, and source scope. Constructors cover trait impls, function calls, impl transformations, ADT transformations, and generic transformations. `AstSubsts` separates type/const arguments and lifetime arguments. `Ctx` is the resolved transformation context with substitution maps, target module, source scope, self-type compatibility, and target edition.

## Control flow
Constructors parse syntactic substitutions from impl trait paths or generic argument lists. `build_ctx` aligns HIR generic parameters with AST arguments, fills defaulted type/const params, builds lifetime substitutions, and transforms defaults left-to-right. `apply` first recursively transforms child paths and identifier patterns, then replaces lifetimes. Path transformation speculatively resolves unqualified source-scope paths, substitutes type/const params, qualifies module definitions through `target_module.find_path`, preserves generic args, rewrites `Self` when target and source self types differ, and carefully handles associated type paths through `<T as Trait>` syntax.

## Dependencies
The module depends on HIR semantic scopes, path finding, display-source-code support, macro expansion prettification, syntax AST factories/editors, `either`, `itertools`, and local `helpers::mod_path_to_ast_with_factory`.

## Integration points
Code generation assists such as add-missing-members and override generation can use this transformation to avoid unresolved copied paths. It also integrates with macro expansion prettification when the target scope is a macro file.

## Risks
The code performs recursive syntax editing and relies on speculative resolution; macro or malformed syntax can produce missed replacements. Const-expression substitution notes ambiguity around curly-braced expressions. Associated item trait qualification chooses the first matching bound under assumptions documented in comments.

## Test/build signals
The local `test_transform_ident_pat` verifies that unit structs, unit variants, consts, and statics in pattern position are qualified while locals and non-pattern definitions are left alone. Broader coverage is likely through assist tests that use generated members.
