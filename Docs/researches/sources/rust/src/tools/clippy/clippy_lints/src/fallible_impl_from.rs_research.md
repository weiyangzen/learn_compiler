# Research: sources/rust/src/tools/clippy/clippy_lints/src/fallible_impl_from.rs

## Purpose
Defines `FALLIBLE_IMPL_FROM`, a nursery lint warning when an `impl From<_>` contains `panic!` or `unwrap`, suggesting `TryFrom` for fallible conversions.

## Important APIs/Data Structures
`FallibleImplFrom` is a `LateLintPass`. `lint_impl_body` defines a local `FindPanicUnwrap` HIR visitor that collects spans of panic macros and `unwrap` calls on `Option` or `Result`.

## Control Flow
`check_item` recognizes trait impls whose trait id is the diagnostic `From`. `lint_impl_body` iterates associated items named `from`, walks each body, records potential failures, and emits one lint at the impl span with notes on failure sites.

## Dependencies
Uses Clippy macro utilities (`is_panic`, `root_macro_call_first_node`), method-chain matching, rustc associated-items lookup, typeck results, and HIR visitors.

## Integration Points
Runs on item-level late linting and depends on diagnostic item tagging for `From`, `Option`, and `Result`.

## Risks
Only `panic!` and `unwrap` are detected; other failure mechanisms are out of scope. It may flag deliberate invariant enforcement in `From` impls.

## Test/Build Signals
Tests should cover `panic!`, `unreachable!`/panic macro resolution, `Option::unwrap`, `Result::unwrap`, non-`from` methods in a `From` impl, non-`From` impls, and nested expressions.
