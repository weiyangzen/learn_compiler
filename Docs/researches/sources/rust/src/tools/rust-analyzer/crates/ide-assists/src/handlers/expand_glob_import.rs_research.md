# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/expand_glob_import.rs

## Purpose

This file implements two rust-analyzer assists for replacing glob use trees with explicit imports. `expand_glob_import` expands private/local glob imports to only the names actually referenced in the current file, while `expand_glob_reexport` expands non-private glob reexports to the visible names exported by a target module or enum. The examples cover `use foo::*` becoming `use foo::{Bar, Baz}` and `pub use foo::*` becoming an explicit public reexport list.

## Important APIs and Data Structures

The public assist entry points are `expand_glob_import` and `expand_glob_reexport`, both registered with `AssistId::refactor_rewrite`. The implementation uses `AssistContext` semantic APIs to find the `*` token, resolve the containing path with `ctx.sema.resolve_path`, inspect the current module through `ctx.sema.scope`, and build edits with `SourceChangeBuilder`.

`Expandable` models the only supported glob targets: `Module(Module)` and `Enum(Enum)`. `Ref` stores a visible name, a resolved `Definition`, and whether that definition is public. `Refs` wraps `Vec<Ref>` and provides filtering helpers, including `used_refs`, which retains references used in the current file and treats traits specially by also checking whether any associated functions are referenced.

Key helpers are `find_parent_and_path`, `build_expanded_import`, `get_export_visibility_kind`, `find_refs_in_mod`, `is_visible_from`, `find_imported_defs`, and `find_names_to_import`.

## Control Flow

Both assists start by finding a star token at the cursor, casting its parent to `ast::UseTree`, finding the enclosing `ast::Use`, and deriving the parent use-tree/list plus module path with `find_parent_and_path`. The target path must resolve to either a module or enum ADT; other path resolutions make the assist inapplicable.

The current module is derived from the scope around the glob. Visibility is checked through `is_visible_from`, including parent module visibility for nested modules and enum visibility for enum globs. `expand_glob_reexport` additionally rejects private visibility (`PubSelf`) and interprets `pub` and `pub(crate)` differently when deciding which items must be publicly exported.

`build_expanded_import` computes the visibility context, collects candidate references from the target with `find_refs_in_mod`, collects explicit imports already present in sibling `use` items with `find_imported_defs`, optionally filters to used references for non-reexport expansion, removes already-imported definitions, and constructs a replacement `UseTreeList`. If only one name is imported from a path-bearing use tree, it strips braces; otherwise it replaces the `*` with a braced list.

## Dependencies

The file depends on HIR definitions and visibility APIs (`hir::{Module, Enum, ModuleDef, Definition-related values}`), IDE database search and source-change infrastructure, `NameRefClass` classification for existing imports, `SearchScope::single_file` for local usage detection, and syntax AST factories/editors for use-tree construction. It also uses `either::Either` for the target syntax node and `stdx::never` for unreachable star-token absence in the selected code path.

## Integration Points

These assists integrate into the `ide-assists` handler set and rely on rust-analyzer semantic resolution to avoid textual expansion. They interact with usage search so local import expansion only keeps names that actually occur in the current file. They also integrate with import de-duplication heuristics by scanning sibling `use` statements and excluding definitions already explicitly imported nearby.

Enum variants are handled as an expansion target, so `use Enum::*` can expand to variants even though module scope enumeration follows a different HIR path. Reexports are sensitive to `pub` versus `pub(crate)` because public reexports require public target definitions visible from the crate root.

## Risks

The sibling-import scan is intentionally local and may miss explicit imports outside adjacent `use` siblings or imports hidden by more complex grouping/aliasing patterns. `Ref.visible_name` may be an alias, so correctness depends on scope enumeration preserving the name actually introduced by the glob. Trait usage detection includes associated functions, but only checks function associated items and only in a single file.

`get_export_visibility_kind` treats `pub(in ...)` and `pub(super)` as private/self visibility, so those reexports are not expanded by this handler. Empty local expansion is allowed and produces `use foo::{}`, as covered by tests, which may be surprising but reflects the current behavior.

## Test and Build Signals

The local test module uses `check_assist` and `check_assist_not_applicable`. Covered behaviors include basic expansion, cycle imports, unused glob expansion, existing explicit names, visibility and inaccessible targets, enum variant expansion, reexport behavior, and non-applicable cases. Build health depends on HIR path resolution, definition usage search, syntax factory output for `use_tree_list`, and assist edit application through the shared test harness.
