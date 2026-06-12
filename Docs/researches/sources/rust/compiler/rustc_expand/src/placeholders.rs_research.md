# Research: sources/rust/compiler/rustc_expand/src/placeholders.rs

## Purpose

This file creates AST placeholders for macro invocations and later replaces those placeholders with expanded AST fragments. It lets expansion reserve a syntactically valid node of the right fragment kind before the real expansion is ready, then splice the completed fragment into the AST through a mutable visitor.

## Important APIs and data structures

- `placeholder(kind, id, vis)` constructs an `AstFragment` placeholder for each `AstFragmentKind`.
- `PlaceholderExpander` owns `expanded_fragments: FxHashMap<NodeId, AstFragment>`.
- `PlaceholderExpander::with_capacity`, `add`, and `remove` manage the fragment map.
- The `MutVisitor` implementation replaces placeholder arms, fields, params, items, expressions, patterns, types, statements, and crates.

## Control flow

`placeholder` builds dummy AST nodes around an empty `MacCall` with `DUMMY_SP`, preserving the provided `NodeId` and optional visibility when relevant. Every supported fragment kind gets an AST shape that can temporarily occupy the syntactic position where the macro was found.

`PlaceholderExpander::add` first recursively visits the new fragment with the same expander, allowing placeholders inside the replacement to be resolved, then inserts it by ID. During AST traversal, each `MutVisitor` hook checks whether the current node is a placeholder or macro-call shell. If so, `remove(id)` extracts the corresponding fragment and converts it to the context-specific AST nodes through `AstFragment::make_*`. Non-placeholder nodes delegate to the standard `walk_*` functions.

Statement replacement has extra semicolon handling: if the original macro invocation used a semicolon style, the visitor preserves that semicolon as an empty statement or attaches it to the final expanded statement when appropriate.

## Dependencies

The file depends on `rustc_ast::mut_visit`, AST node types, `AssocCtxt`, `Safety`, `Delimiter`, `rustc_span::{DUMMY_SP, Ident}`, `smallvec`, `thin_vec`, `FxHashMap`, and `crate::expand::{AstFragment, AstFragmentKind}`.

## Integration points

Expansion code creates placeholders while collecting or deferring macro invocations, then feeds real fragments into `PlaceholderExpander`. The visitor is the bridge between expansion results and the mutable AST. `macro_rules.rs` and `proc_macro.rs` produce fragments/tokens that eventually become entries consumed here.

## Risks

`remove(id).unwrap()` assumes every placeholder encountered has a corresponding expanded fragment; missing entries panic. Placeholder detection is partly structural, for example item placeholders use `ItemKind::MacCall`, so real unresolved macro calls must not be visited by this expander at the wrong time. Fragment kind conversion must match the placeholder context exactly, or `make_*` calls will fail or produce invalid AST. Semicolon preservation for statement macros is intentionally policy-heavy and references known limitations around preserving original semicolon spans.

## Test/build signals

Tests should cover every `AstFragmentKind`, nested placeholders inside replacement fragments, item/assoc/foreign item replacement, optional expression removal, statement macro semicolon behavior for empty and nonempty expansions, crate-level replacement, and visibility preservation for item-like placeholders. A build signal is any trait method signature drift in `MutVisitor` or new `AstFragmentKind` variants not handled by `placeholder`.
