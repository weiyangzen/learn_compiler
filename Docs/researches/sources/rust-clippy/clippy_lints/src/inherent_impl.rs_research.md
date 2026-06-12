# Research: sources/rust-clippy/clippy_lints/src/inherent_impl.rs

## Purpose
`inherent_impl.rs` implements `MULTIPLE_INHERENT_IMPL`. It reports multiple inherent `impl` blocks for the same type when they could be grouped, with configurable scope of module, file, or whole crate.

## Important APIs/data structures
`MultipleInherentImpl` stores `InherentImplLintScope`. `Criterion` models the configured grouping key: module, file, or crate. `type_map` maps `(impl_ty, predicates, criterion, is_test)` to the first seen impl. `IdOrSpan` lazily caches the first impl span.

## Control flow
The pass runs in `check_crate_post`, using `tcx.crate_inherent_impls(())` to inspect all inherent impls after traversal. It skips types with fewer than two impls or type-level allowances. For each impl it computes the self type, sorted predicates, configured criterion, and cfg-test status. The first matching key is stored; subsequent matching keys produce lint spans if both impl spans are eligible. Output is sorted by span before diagnostics.

## Dependencies
The lint depends on rustc inherent impl queries, type and predicate queries, HIR parent module/file lookup, cfg-test helpers, `fulfill_or_allowed`, and source map file names.

## Integration points
`lib.rs` registers it as a late pass with `MultipleInherentImpl::new(conf)`. Config determines how aggressively impls are grouped, and cfg-test separation prevents mixing test-only impls with normal impls.

## Risks
`crate_inherent_impls` ordering is unspecified, so sorting diagnostics is necessary. Predicate comparison is string-sorted debug output, which is pragmatic but brittle. Generated impls and allowed spans must be filtered carefully.

## Test/build signals
Tests should cover module/file/crate scopes, generic predicates, cfg(test) separation, macro expansions, lint allowances on type and impl blocks, and deterministic diagnostic order. Build risks center on rustc inherent impl and predicate APIs.
