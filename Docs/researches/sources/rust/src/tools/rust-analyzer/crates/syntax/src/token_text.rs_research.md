# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/token_text.rs

## Purpose
Defines an owned-or-borrowed string wrapper for token text, avoiding allocation when borrowed text is available while still supporting green-token-owned text.

## Important APIs/data structures
`TokenText<'a>` wraps `Repr::Borrowed(&'a str)` or `Repr::Owned(GreenToken)`. APIs are `borrowed`, crate-private `owned`, and `as_str`. It implements `Deref<str>`, `AsRef<str>`, conversions to `String` and `SmolStr`, comparisons, ordering, `Display`, and `Debug`.

## Control flow
Consumers call `as_str` or use deref/trait impls; the wrapper dispatches to the borrowed string or green token text.

## Dependencies
Uses `rowan::GreenToken` and `smol_str::SmolStr`.

## Integration points
Re-exported by `lib.rs` for AST token APIs that need flexible text ownership.

## Risks
Equality and ordering are text-only and ignore token kind/source. Owned green tokens keep token storage alive.

## Test/build signals
No local tests; behavior is covered indirectly by AST token consumers.
