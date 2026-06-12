# Research: sources/rust/src/tools/clippy/clippy_lints/src/inherent_impl.rs

## Purpose
This file implements `MULTIPLE_INHERENT_IMPL`, warning when a type has multiple inherent impl blocks that could be grouped, within a configured module/file/crate scope.

## Important APIs/Data Structures
`MultipleInherentImpl` stores `InherentImplLintScope`. `Criterion` represents the selected grouping scope: module, file, or crate. `IdOrSpan` lazily stores the first impl's ID or span. The pass builds a map keyed by `(impl_ty, sorted predicates, criterion, is_test)`.

## Control Flow
`check_crate_post` obtains all crate inherent impls, skips types with fewer than two impls or lint allow/expect on the type, then iterates each impl. It computes the impl type, configured criterion, test status, and sorted predicates to avoid conflating different generic bounds. The first impl per key is stored; later impls with the same key produce a lint span paired with the first span. Lint output is sorted by source order before emission.

## Dependencies
The implementation depends on `crate_inherent_impls`, type and predicate queries, source-file lookup, cfg-test helpers, lint allowance helpers, and HIR item/span lookup.

## Integration Points
This standalone restriction lint is configured by `Conf::inherent_impl_lint_scope`. It runs post-crate because it needs the complete inherent impl table.

## Risks
Compiler ordering of inherent impl tables is normalized by sorting only at output time. Predicate string sorting is a pragmatic comparison method. Test cfg status is part of the key so test-only impl organization is separated.

## Test/Build Signals
Tests should cover module/file/crate scopes, generic impls with different predicates, cfg(test) impls, macro-expanded impls, lint allowances on type and impl, and stable diagnostic ordering.
