# Research: sources/rust/src/tools/rustfmt/src/visitor.rs

## Purpose
Defines rustfmt's main AST visitor that walks parsed Rust items, statements, blocks, macros, attributes, and modules while constructing formatted output and a `FormatReport`.

## Important APIs/Data Structures
Key structures are `SnippetProvider` and `FmtVisitor`. Important methods include `visit_block`, `visit_fn`, `visit_item`, `visit_stmt`, `close_block`, `format_missing`, `push_rewrite`, `visit_attrs`, `with_context`, and module/item-specific visit helpers. It implements visitor-style dispatch over `rustc_ast` nodes.

## Control Flow
The visitor tracks `last_pos`, indentation, skip context, line number, skipped ranges, and macro rewrite state. It emits missing source between formatted nodes, rewrites AST nodes through `RewriteContext`, handles skip attributes specially, recurses into blocks/modules/items, formats comments around braces, and accumulates errors in `FormatReport`.

## Dependencies
Depends on `rustc_ast::visit`, span utilities, config, item formatting, macro formatting, comments, skip handling, statement/type rewrite traits, module metadata, parse session, and formatting error/report types.

## Integration Points
This is the central integration point between parsing and all formatting modules. Most rustfmt behavior ultimately flows through this visitor, which coordinates source snippets, comments, attributes, modules, and rewrite implementations.

## Risks
Risks are high because visitor state is mutable and span-driven. Off-by-one span movement, skipped range handling, macro fallback, or indentation updates can affect many unrelated fixtures. Drop propagation of macro rewrite failure also means nested visitors must preserve parent context correctly.

## Test/Build Signals
Signals are broad rustfmt fixture tests, module-resolution tests, stdin tests, coverage tests, and any failures showing missing comments, duplicated text, bad indentation, or unexpected skipped ranges.
