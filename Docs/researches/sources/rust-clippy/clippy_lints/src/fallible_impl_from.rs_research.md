# Research: sources/rust-clippy/clippy_lints/src/fallible_impl_from.rs

## Purpose
Implements `FALLIBLE_IMPL_FROM`, warning when an `impl From<_>` contains `panic!` or `unwrap()` and should likely be `TryFrom`.

## Important APIs/Data Structures
The pass detects `impl From` via `tcx.impl_trait_id` and diagnostic item `sym::From`. `lint_impl_body` defines a `FindPanicUnwrap` HIR visitor that collects failure spans.

## Control Flow
`check_item` matches trait impl items whose trait is `From`. It then iterates associated functions named `from`, obtains their bodies and typeck results, and visits all expressions. The visitor records root panic macro calls and `.unwrap()` chains on `Option` or `Result`. If any are found, the lint is emitted on the impl with notes pointing to potential failures.

## Dependencies
Depends on Clippy macro helpers, `method_chain_args`, rustc associated-items queries, HIR visitors, and type diagnostic names.

## Integration Points
The lint is tied to the standard `From` trait diagnostic item and only inspects the `from` associated function body.

## Risks
It catches obvious panics and unwraps but not all fallible behavior. It may flag deliberate panics in `From`, which is why it is nursery rather than correctness.

## Test/Build Signals
Tests should cover panic macros, `Option::unwrap`, `Result::unwrap`, unrelated unwrap methods, non-From impls, multiple associated items, and span notes.
