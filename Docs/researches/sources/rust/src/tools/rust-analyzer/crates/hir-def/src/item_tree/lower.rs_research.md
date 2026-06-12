# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_tree/lower.rs

## Purpose
`item_tree/lower.rs` converts syntax AST nodes into the compact `ItemTree` representation. It handles source files, macro item roots, macro statement roots, block item trees, all supported item kinds, extern-block children, use-tree syntax, and unresolved raw visibility.

## Important APIs and Data Structures
`Ctx<'db>` owns the lowering state: database, in-progress `ItemTree`, source AST ID map, lazily loaded span map, file ID, crate cfg options, top-level item list, and deduplicated visibility arena.

Primary entry points are `Ctx::new`, `lower_module_items`, `lower_macro_stmts`, and `lower_block`. Item-specific methods lower structs, unions, enums, functions, type aliases, statics, consts, modules, traits, impls, uses, extern crates, macro calls, macro rules, macro 2.0 defs, and extern blocks.

`UseTreeLowering` lowers `ast::UseTree` into `UseTree` while also allocating a mapping arena of source use-tree nodes. Free helpers `lower_use_tree` and `visibility_from_ast` expose use-tree and visibility lowering to other item-tree consumers.

## Control Flow
The lowering context walks item owners and calls `lower_mod_item` for every `ast::Item`. Each branch extracts the data needed for name resolution: names, visibility IDs, item shape, impl kind, macro path and `ExpandTo`, module inline children, or use-tree contents. After each item is lowered, `lower_mod_item` lowers item attributes and stores them if non-empty.

Inline modules recursively lower their item lists into `ModKind::Inline`; outline modules become `ModKind::Outline`. Macro statements and block item trees treat expression-position macro calls as item-producing calls when syntax parsed them as expression statements or tail expressions. Extern blocks lower children as normal mod items so macros inside extern blocks can later expand into extern-block items.

Visibility lowering maps common visibilities to sentinel IDs and interns custom module visibilities in the visibility arena. Use-tree lowering distinguishes prefixed lists, globs, aliases, `as _`, invalid globs-with-aliases, and invalid empty paths.

## Dependencies
The file depends on syntax AST traits, `base_db::Crate`, `cfg::CfgOptions`, `hir_expand` file/path/name/span-map APIs, `span::AstIdMap`, `la_arena::Arena`, and item-tree data types. It calls `DefDatabase` for AST IDs, span maps, and cfg options.

## Integration Points
`item_tree.rs` invokes these lowering routines from salsa queries. Name resolution consumes lowered items and expanded uses. Macro expansion depends on `MacroCall` carrying path, expansion target, and syntax context. Visibility resolution later turns `RawVisibility` into semantic `Visibility`. Tests in `item_tree/tests.rs` validate the debug-print surface of this lowered representation.

## Risks
Lowering omits items without required names, so broken syntax recovery must be deliberate. Macro calls in statements and block tails need special handling because syntax may classify them as expressions even when they expand to items. Extern-block children must remain context-neutral for macro expansion correctness. Use-tree lowering silently returns `None` for invalid shapes, which can affect diagnostics if callers expect a node. Visibility and path lowering are hygiene-sensitive through syntax contexts.

## Test/Build Signals
Item-tree pretty tests exercise most branches: imports, extern blocks, ADTs, functions, modules, macro calls, `pub(self)`, and crate attrs. Coverage markers document edge cases such as broken modules, glob enum groups, super-path concatenation, macro statements, and trailing macro expressions.
