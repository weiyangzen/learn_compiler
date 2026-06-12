# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_qualified_name_with_use.rs

## Purpose
This handler adds a `use` item for a fully qualified path and shortens matching paths in the same import scope. It turns uses like `std::collections::HashMap` into `HashMap` after inserting `use std::collections::HashMap;`.

## Important APIs/Data Structures
The entry point is `replace_qualified_name_with_use(acc, ctx)`. Helpers include `target_path`, `drop_generic_args`, `shorten_paths`, `maybe_replace_path`, and `path_eq_no_generics`. It works with `ast::Path`, `PathResolution`, `ModuleDef`, `AsAssocItem`, `ImportScope`, `insert_use_with_editor`, `SyntaxEditor`, and `mod_path_to_ast_with_factory`.

## Control Flow
The assist finds a path at the cursor and immediately rejects paths inside `use` trees. `target_path` adjusts the selected path when the cursor is on a first segment, enum variant, or associated item path so the import target is the intended module item. The first qualifier is resolved and must be a module. If the path starts with a normal name, the handler tries to find a use path from the current module to that qualifier, preserving existing reachable import style.

In the edit, the handler creates an editor for the import scope, shortens all matching descendant paths except those inside `use` items and submodules, drops generic arguments from the import path, optionally prepends a discovered qualifier, inserts the use item, and adds the file edit.

## Dependencies
It depends on HIR path resolution, module path display, import insertion utilities, syntax AST traversal, and edition-aware path construction. The path comparison logic deliberately ignores generic argument lists but checks segment names and colon-colon presence.

## Integration Points
The assist integrates with rust-analyzer's shared import insertion configuration through `ctx.config.insert_use`, and with module path discovery through `find_use_path`. It can reuse existing qualified imports and can shorten multiple affected paths inside the same scope in one edit.

## Risks
`shorten_paths` intentionally skips submodules, but the comment notes `super::*` imports could make this approximation incomplete. Path comparison ignores generics, which is required for imports but needs care when shortening nested paths. Associated item and enum variant handling is subtle because importing the wrong segment can produce invalid or less useful code.

## Test/Build Signals
Tests cover already imported modules, adding new imports, running on first segments, enum variants, associated types, replacing all affected paths, skipping submodules and `use` items, reusing path qualifiers, dropping generic args in imports, and avoiding associated item paths.
