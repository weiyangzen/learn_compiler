# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_missing_impl_members.rs

## Purpose
This handler scaffolds missing trait implementation members and, in a related mode, default members available for override. It inserts associated types, consts, and functions into an `impl Trait for Type` block using semantic trait information.

## Important APIs/Data Structures
`add_missing_impl_members` adds required items. `add_missing_default_members` adds default items. Both call `add_missing_impl_members_inner`, which is parameterized by `DefaultMethods`, `IgnoreAssocItems`, assist id, and label. `try_gen_trait_body` can synthesize method bodies for some traits by delegating to `gen_trait_fn_body`. Most member generation comes from shared utilities: `get_missing_assoc_items`, `filter_assoc_items`, and `add_trait_assoc_items_to_impl`.

## Control Flow
The handler finds an `ast::Impl`, resolves it to HIR, rejects cursor locations inside nested blocks or parameter lists, obtains the trait reference, adjusts doc-hidden filtering for local traits, and computes missing associated items. The edit generates AST items with substitutions in the target scope, optionally replaces the first generated required function body with a trait-derived body, inserts items into an existing assoc item list or creates braces if absent, and adds snippet annotations to the first `todo!()` or first item.

## Dependencies
It depends on HIR source mapping, syntax AST factories/editors, `Edition`, local assist context/accumulator, and assist utilities for trait item filtering, substitution, default method handling, and body generation.

## Integration Points
The assists register quick-fix IDs `add_impl_missing_members` and `add_impl_default_members`. They integrate with HIR trait solving, semantic scopes, source generation, snippet support, and VFS file edits. They are central quick fixes for diagnostics about incomplete trait impls.

## Risks
The real complexity is in substitution of type, lifetime, const, defaulted, alias, and associated type values into generated members. Cursor filtering must avoid offering the assist inside nested code. Doc-hidden behavior differs for local versus external traits. Snippet placement must remain stable when the generated first item is transformed.

## Test/Build Signals
The extensive local test module uses `check_assist` and `check_assist_not_applicable`. It covers required/default members, empty or brace-less impls, generic/lifetime/const substitution, default consts, associated types, generated method bodies, visibility/doc-hidden behavior, aliases, cross-module paths, extern-crate cases, snippet placeholders, and non-applicability when no members are missing.
