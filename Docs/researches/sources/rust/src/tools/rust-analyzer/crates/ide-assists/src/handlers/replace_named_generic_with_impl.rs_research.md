# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_named_generic_with_impl.rs

## Purpose
This handler rewrites a named generic type parameter on a function into `impl Trait` in argument positions. For example, it converts `fn new<P: AsRef<Path>>(location: P)` into `fn new(location: impl AsRef<Path>)` when all uses of `P` are confined to the parameter list.

## Important APIs/Data Structures
The entry point is `replace_named_generic_with_impl(acc, ctx)`. Helpers are `find_path_type`, `find_usages`, and `check_valid_usages`. It uses `ast::TypeParam`, `ast::Fn`, `ast::PathType`, `HasGenericParams`, `HasTypeBounds`, `Definition::GenericParam`, `UsageSearchResult`, `SearchScope`, and `FileRange`.

## Control Flow
The assist locates a type parameter at the cursor, finds the surrounding function, resolves the type parameter to a HIR definition, and searches for all references inside that function's file range. It rejects cases with no usages or usages outside the function parameter list. For each usage, `find_path_type` walks macro-aware ancestors to ensure the reference is a replaceable path type and not an associated type path, type-qualified segment, invalid `dyn`/`impl` nesting, or other unsupported context.

During editing, the selected generic parameter is removed from the function generic parameter list. If it was the only parameter, the entire generic parameter list is deleted; otherwise a new list is built without it. Each valid path type usage is replaced with `impl <bounds>`, defaulting to `impl Sized` when the generic parameter has no explicit bounds.

## Dependencies
The implementation depends on semantic usage search, text ranges, macro-aware ancestor traversal, and syntax factory helpers for generic parameter lists and `impl Trait` types. It uses `match_ast!` to classify ancestor nodes during validation.

## Integration Points
The assist is a refactor rewrite registered as `replace_named_generic_with_impl`. It integrates with rust-analyzer's definition and usage infrastructure to avoid rewriting generics used in return types, where clauses, function bodies, or other positions where `impl Trait` would not preserve the function signature.

## Risks
The validation in `find_path_type` is heuristic and intentionally conservative. Complex generic nesting, associated types, `dyn Trait`, outer `impl Trait`, and macro-produced syntax can be rejected even if a human could rewrite them. Defaulting an unbounded parameter to `impl Sized` is syntactically explicit but changes the textual API surface.

## Test/Build Signals
Tests cover single and multiple parameter uses, generic arguments in parameter types, multiple generic parameters, unbounded parameters, multiple bounds, and many not-applicable cases such as where clauses, type aliases, return types, function bodies, outer trait aliases, and nested associated type uses.
