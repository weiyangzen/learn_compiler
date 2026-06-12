# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/navigation_target.rs

## Purpose

`navigation_target.rs` defines the central data model and conversion layer for "go to" targets in rust-analyzer. It converts HIR definitions, file symbols, locals, modules, macros, builtins, and macro-expanded ranges into `NavigationTarget` values that editor clients can display and navigate to.

## Important APIs/data structures

- `NavigationTarget` contains `file_id`, `full_range`, optional `focus_range`, `name`, `kind`, optional `container_name`, `description`, docs, and optional alias.
- `NavigationTarget::focus_or_full_range` chooses the cursor/focus range when present.
- `NavigationTarget::from_module_to_decl`, `from_named`, `from_named_with_range`, and `from_syntax` are constructors for common source shapes.
- `ToNav` converts definitions that always have a navigation target.
- `TryToNav` converts definitions that may lack navigable source.
- `ToNavFromAst` maps HIR definitions with source AST nodes to symbol kinds and container names.
- `UpmappingResult<T>` carries a call-site target and optional macro definition-site target.
- `orig_range_with_focus_r` and related helpers map HIR/macro ranges back to original file ranges.

## Control flow

The file is mostly a conversion matrix. `TryToNav for Definition` and `TryToNav for hir::ModuleDef` dispatch on enum variants and delegate to specialized implementations. Generic `TryToNav` for HIR items with `HasSource`, `HasDocs`, `HirDisplay`, and `HasName` creates a navigation target from the source range, then fills docs, display description, and container name.

Modules use declaration source when available or definition source otherwise. Fields distinguish named and tuple fields. Builtin types locate the standard library primitive documentation module. Macro-aware range helpers map syntax ranges out of macro files, sometimes returning both the macro call site and macro definition site. `UpmappingResult` can be iterated to expose both targets or mapped to transform wrapped values.

## Dependencies

- `hir` supplies definitions, source mappings, display, docs, crate origins, macro file IDs, and symbol metadata.
- `ide_db` supplies file IDs/ranges, symbol kinds, definitions, fixture upmapping, famous definitions, and documentation.
- `syntax` supplies AST traits, syntax nodes, pointers, and ranges.
- `arrayvec` stores up to two upmapped targets without heap-heavy machinery.
- `either` handles source variants such as file symbols and extern crate aliases.
- `stdx::never` records unexpected enum/source combinations.

## Integration points

This module is used by symbol search, goto definition/declaration, references, parent-module navigation, hover-like descriptions, and tests that need deterministic navigation output. Other researched files use it directly: `references.rs` emits declarations as `NavigationTarget`, and `parent_module.rs` builds navigation targets for module declarations.

## Risks

- Macro range upmapping is complex and has several fallback paths; incorrect context handling can point clients at macro calls instead of generated definitions or vice versa.
- Several definition kinds return `None`, including tuple fields, tool modules, built-in attrs, and inline asm register classes.
- Builtin type navigation depends on finding `std` and the expected primitive documentation module.
- Container names for block owners are explicitly incomplete.
- `full_range` and `focus_range` invariants are important for clients and are enforced by construction discipline rather than a type-level guarantee.

## Test/build signals

The in-file tests cover symbol navigation rendering, case-sensitive symbol search expectations, and hiding internal `__` symbols unless explicitly queried. Broader build signals come from all `TryToNav` callers compiling against current HIR enum variants and from reference/navigation tests that validate macro upmapping behavior.
