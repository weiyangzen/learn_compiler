# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_unused_imports.rs

## Purpose
Implements `remove_unused_imports`, a quick fix that removes unused `use` trees within the current selection while preserving imports that are referenced in the relevant module scope.

## Important APIs/data structures
- `remove_unused_imports(acc, ctx)` is the assist entry point.
- `is_path_per_ns_unused_in_scope`, `is_path_unused_in_scope`, and `is_trait_unused_in_scope` decide usage for resolved imports.
- `used_once_in_scope` performs reference search and ignores references categorized as imports.
- `module_search_scope(db, module)` builds search scopes for a module excluding inline child module ranges.
- `FxHashMap<Module, Vec<SearchScope>>` caches computed scopes per module.
- HIR types include `PathResolution`, `PathResolutionPerNs`, `ModuleDef`, `ModuleSource`, `Definition`, and `SearchScope`.
- `ast::UseTree::remove_recursive` cleans up parent use-tree syntax after deleting leaves.

## Control flow
1. Determines the selected syntax node from the covering element.
2. Collects `ast::Use` ancestors and descendant uses intersecting the trimmed selection.
3. Walks each use's leaf `UseTree` nodes, skipping nested use-tree lists.
4. For each use tree, resolves the path per namespace and obtains or computes the module search scope.
5. Handles braced globs by looking at the parent path and checking whether any exported child definition is used.
6. For non-globs, checks all resolved namespaces; trait imports also check trait assoc items.
7. If any unused use trees are found, registers a quick fix that deletes each unused leaf and then calls `remove_recursive` to clean empty braces or use items.

## Dependencies
- Depends heavily on HIR path resolution and semantic reference search.
- Depends on reference categories to avoid counting the import declaration itself as a use.
- Depends on module source mapping, including macro call source mapping, to build accurate search scopes.
- Uses syntax cleanup logic from `ast::Rename`/use-tree editing.

## Integration points
- Registered as `AssistId::quick_fix("remove_unused_imports")`.
- Intended to support diagnostics or user selection over one or many imports.
- Interacts with search infrastructure across files through `SearchScope::file_range` and `SearchScope::single_file`.

## Risks
- Usage detection across traits is subtle because importing a trait may be needed for method resolution even if the trait name itself is not referenced.
- Globs require scanning module scope children; false negatives can preserve unused globs, while false positives could remove required imports.
- Search scope construction must exclude child inline modules so imports are judged in the correct module scope.
- Macro-originated modules and path renames increase source mapping complexity.

## Test/build signals
- Tests cover simple removal, precision with shadowing, trait name and trait method uses, renamed imports, globs, nested imports, grouped imports, macro-related cases, derive paths, submodule scopes, and not-applicable used imports.
- Build signal is semantic assist tests using HIR search and fixture modules.
