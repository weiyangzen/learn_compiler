# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_borrowed_ref.rs

## Purpose
Implements `NEEDLESS_BORROWED_REFERENCE`, removing patterns that destructure a reference and then immediately bind inner values with `ref`.

## Important APIs/Data Structures
`NeedlessBorrowedRef` is a late pattern pass. `check_subpatterns` builds multipart suggestions for slice, tuple, tuple-struct, and struct patterns whose subpatterns are all `ref` bindings or wildcards.

## Control Flow
`check_pat` detects immutable, unpinned reference patterns not from expansion and not inside OR-patterns. It handles direct `&ref ident`, all-ref slice patterns, tuple patterns, tuple structs, and struct fields, removing the outer `&` and each inner `ref`.

## Dependencies
Uses HIR pattern structures, parent-pattern iteration, binding modes, `Pinnedness`, diagnostics, and machine-applicable multipart suggestions.

## Integration Points
Registered with `declare_lint_pass!(NeedlessBorrowedRef => [NEEDLESS_BORROWED_REFERENCE])`.

## Risks
OR-pattern bindings must have consistent binding modes, so these are skipped. Mixed subpatterns abort suggestions. The lint only targets immutable `ref`, not `ref mut`.

## Test/Build Signals
Tests should cover direct `&ref`, slices with rest/wildcards, tuples, tuple structs, structs, mixed subpatterns, OR patterns, `ref mut`, pinned patterns, macro expansions, and nested references.
