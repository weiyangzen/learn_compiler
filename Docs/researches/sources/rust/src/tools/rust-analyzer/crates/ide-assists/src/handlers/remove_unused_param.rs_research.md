# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_unused_param.rs

## Purpose
Implements `remove_unused_param`, a refactor that removes an unused function parameter from the function signature and removes the corresponding argument at call sites.

## Important APIs/data structures
- `remove_unused_param(acc, ctx)` is the assist entry point.
- `process_usages(ctx, builder, editioned_file_id, references, arg_to_remove, is_self_present)` applies call-site deletions in each referenced file.
- `process_usage(source_file, FileReference, arg_to_remove, is_self_present)` locates call or method-call syntax around a function reference.
- `range_to_remove(node)` and `elements_to_remove(node)` compute comma/whitespace-aware deletion spans.
- HIR `Definition::Function` and `Definition::Local` drive function reference search and parameter usage checks.
- `EditionedFileId`, `SourceFile`, `FileReference`, and syntax LCA utilities support multi-file edits.

## Control flow
1. Finds an `ast::Param` at the cursor and requires an identifier pattern.
2. Finds the containing function and detects whether a self parameter exists.
3. Rejects functions inside trait impls to avoid changing trait contract signatures.
4. Computes the parameter index, adjusting for explicit self in signatures.
5. Resolves the function and parameter local definitions.
6. Rejects if the parameter local has any usages.
7. Registers a refactor that deletes the parameter syntax with comma/whitespace handling.
8. Searches all function references and removes the matching argument from call expressions or method-call expressions, adjusting the index for method calls with implicit receiver.

## Dependencies
- Depends on HIR definition and usage search for both the function and parameter local.
- Depends on syntax range lookup (`find_node_at_range`) to map references back to call nodes.
- Uses syntax element deletion rather than text ranges so comma and whitespace cleanup can be shared.

## Integration points
- Registered as `AssistId::refactor("remove_unused_param")`.
- Produces multi-file source changes when the function is called from other files.
- Exposes `range_to_remove` and `elements_to_remove` as crate-visible helpers, suggesting reuse by related assists.

## Risks
- Trait impl methods are rejected, but other public API changes may still affect downstream code outside the search scope.
- Higher-order function references, function pointers, macro-generated calls, or unusual call syntax may not be updated.
- Self parameter indexing is subtle because signatures and method call syntax count self differently.
- Call-site editing depends on references pointing at the callee expression or method name.

## Test/build signals
- Tests cover first/middle/last/single parameter removal, trailing commas, namespaced calls, generic calls, inferred generic calls, used-parameter rejection, trait impl rejection, method call self adjustment, and multi-file style fixtures.
- Coverage markers record trait impl rejection and used-parameter preservation.
