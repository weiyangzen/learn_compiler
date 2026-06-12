# Research: sources/rust/compiler/rustc_resolve/src/build_reduced_graph.rs

## Purpose

`build_reduced_graph.rs` integrates freshly parsed or macro-expanded AST fragments into resolver module structures. It defines local and external module bindings, records imports before full import resolution, builds module scopes for items/blocks/enums/traits, registers macros and macro invocations, and resolves item visibility early where possible.

## Important APIs and Data Structures

- `Resolver::plant_decl_into_local_module()`, `define_local()`, and `define_extern()` create declarations in local or external modules.
- Module lookup helpers include `get_nearest_non_block_module()`, `expect_module()`, `get_module()`, `expn_def_scope()`, and `macro_def_scope()`.
- Macro helpers include `get_macro()`, `get_macro_by_def_id()`, `register_macros_for_all_crates()`, `define_macro()`, `proc_macro_stub()`, and `insert_unused_macro()`.
- Import construction uses `ImportData`, `ImportKind`, `add_import()`, and `build_reduced_graph_for_use_tree()`.
- Item graph construction is centered on `build_reduced_graph_for_item()`, `build_reduced_graph_for_extern_crate()`, `build_reduced_graph_for_foreign_item()`, `build_reduced_graph_for_block()`, and `build_reduced_graph_for_struct_variant()`.
- `DefCollector` extension methods `brg_visit_item()`, `brg_visit_block()`, `brg_visit_assoc_item()`, `visit_assoc_item_mac_call()`, `brg_visit_field_def()`, and `brg_visit_variant()` connect definition collection to reduced-graph construction.

## Control Flow

After `DefCollector` creates a `LocalDefId`, its `brg_*` methods call this file's graph builders. Items are classified by namespace: modules, enums, traits, structs, unions, aliases, functions, statics, consts, extern crates, imports, and macro definitions all create different declarations or module scopes. `use` trees are recursively lowered into import records and stored as indeterminate imports, glob lists, or per-namespace single-import candidates. Macro calls are recorded as unexpanded invocations in the current module or impl context.

External modules are lazily built from metadata children. Visibility resolution tries to resolve restricted paths immediately, delaying failures when necessary. `macro_use`, `macro_export`, proc-macro attributes, and `macro_rules` definitions update macro scopes, macro maps, unused macro tracking, and the macro-use prelude.

## Dependencies

The file depends on AST visitors and item kinds, `rustc_expand` syntax extensions, HIR namespaces/definitions, metadata `ModChild` and `Reexport`, `TyCtxtFeed`, visibility types, hygiene expansion IDs, resolver core types from `crate`, import data structures, macro scope data structures, diagnostics, and `DefCollector`.

## Integration Points

`def_collector.rs` calls the `brg_*` methods while walking AST fragments. `imports.rs` later resolves imports created here. `check_unused.rs` consumes `potentially_unused_imports`, macro-use imports, extern-crate imports, and visibility/import-use maps produced here. Metadata-backed external modules feed name lookup for foreign crates and macro def-site hygiene.

## Risks

Namespace placement is subtle: structs and variants can define both type and value names, traits/enums create modules, impl items feed lookup keys differently from trait items, and underscore imports deliberately avoid usable bindings. Edition-specific path-root insertion for `use` trees affects 2015 compatibility. Visibility resolution can be speculative or final and must not feed tables twice. Macro scope updates are order-sensitive, especially around `macro_rules`, `macro_use`, `macro_export`, and expanded fragments.

## Test and Build Signals

Signals include name-resolution UI tests for imports, globs, extern crates, visibilities, enum/trait scopes, struct constructors, block items, macro scope ordering, `macro_use`/`macro_export`, proc-macro stubs, and metadata-backed external crate lookup. Bootstrap build success and resolver tracing without delayed bugs are broad integration signals.
