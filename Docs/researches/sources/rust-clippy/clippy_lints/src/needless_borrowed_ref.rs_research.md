# Research: sources/rust-clippy/clippy_lints/src/needless_borrowed_ref.rs

## Purpose
Implements `NEEDLESS_BORROWED_REFERENCE`, detecting patterns that dereference a reference and immediately bind inner values with `ref`, such as `&ref x` or `&[ref a, ref b]`.

## Important APIs/Data Structures
`NeedlessBorrowedRef` is the pass. `check_subpatterns` builds multipart suggestions for slice, tuple, tuple-struct, and struct subpatterns when every relevant subpattern is `ref` binding or wildcard.

## Control Flow
`check_pat` looks for non-expanded immutable reference patterns not inside an OR pattern. For a direct `&ref ident`, it suggests removing the leading `&ref`. For slices, tuples, tuple structs, and structs, it verifies all subpatterns can drop `ref`, adds deletion spans for each `ref`, adds a deletion span for the outer `&`, and emits a multipart suggestion.

## Dependencies
The lint depends on rustc HIR pattern kinds, binding modes, parent pattern iteration, pinnedness/mutability metadata, and diagnostic suggestions.

## Integration Points
It is registered with `declare_lint_pass!(NeedlessBorrowedRef => [NEEDLESS_BORROWED_REFERENCE])` and runs as a late lint to use HIR parent traversal.

## Risks
OR patterns are skipped because binding modes must be consistent across arms. Mixed subpatterns abort the aggregate suggestion to avoid changing semantics. The lint intentionally targets immutable `ref`, not `ref mut`.

## Test/Build Signals
Tests should cover direct `&ref`, slices with all `ref`, tuple/struct patterns, wildcards, mixed subpatterns that should not lint, OR patterns, `ref mut`, pinned patterns, and macro expansions.
