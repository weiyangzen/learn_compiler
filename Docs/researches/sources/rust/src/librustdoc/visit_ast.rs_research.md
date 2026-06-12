# Research: sources/rust/src/librustdoc/visit_ast.rs

## Purpose
This module visits rustc HIR and builds rustdoc's pre-cleaning module tree, resolving what items, reexports, modules, foreign items, and impl placeholders should be documented.

## Important APIs/Data Structures
`Module` stores module metadata, nested modules, ordinary items, inlined foreigns, and foreign items. `ItemEntry`, `InlinedForeign`, and `Foreign` represent entries collected for cleaning. `RustdocVisitor` holds `DocContext`, reexport recursion guards, inlining state, public-path state, exact paths, a module stack, and body/importability state.

## Control Flow
`RustdocVisitor::visit` traverses the root module, then adds top-level `#[macro_export] macro_rules!` reexports. `visit_mod_contents` visits non-glob imports first and glob imports second to mirror import precedence. `maybe_inline_local` decides whether a `pub use` target should be locally or externally inlined, respecting JSON output, `doc(inline/no_inline)`, hidden docs, private items, glob imports, and recursion guards. `visit_item_inner` handles HIR item kinds, imports, macros, modules, const underscore exclusions, and impl placeholders. The HIR visitor also walks bodies to collect impls inside bodies while suppressing normal nested items.

## Dependencies
The module depends on rustc HIR visitor APIs, def ids, effective visibility/cache state, doc-hidden helpers, reexport chains, and `visit_lib::lib_embargo_visit_item` for external reachability.

## Integration Points
This is an early rustdoc pipeline stage feeding the clean phase. It also fills `cx.cache.exact_paths` and `cx.cache.inlined_items`.

## Risks
Inlining rules are complex and output-format dependent. Reexport cycles, hidden modules, macro exports, and glob precedence are common sources of subtle duplication or omission bugs.

## Test/Build Signals
No local tests are present. Compile-time HIR API checks and rustdoc integration tests around reexports, macros, imports, and inlining are the primary signals.
