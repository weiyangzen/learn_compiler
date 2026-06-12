# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/tree/tests.rs

## Purpose
This file contains exhaustive unit tests for Tree Borrows location-state semantics. It validates algebraic properties that are hard to assert with example tests: read/read commutation, soundness of tree compaction, protected noalias behavior, and the conditions under which a protected spurious read can be inserted without changing observable behavior.

## Important APIs/data structures
The tests extend `Exhaustive` for `LocationState`, filtering to states that are possible and normalizing `IdempotentForeignAccess` as a cache-like field. `LocationState::compatible_with_protector` is a test helper that mirrors protector constraints. The `spurious_read` module defines model-only structures such as `PtrSelector`, `RelPosXY`, `TestAccess`, `TestEvent`, `LocStateProt`, `LocStateProtPair`, `OpaqueCode`, and `Pattern` to represent two-pointer executions at a single location.

## Control flow
`all_read_accesses_commute` iterates over every pair of access relatedness values, protector state, and possible location state, then compares both read orderings. `tree_compacting_is_sound` enumerates parent/child state pairs and checks that `can_be_replaced_by_child` is preserved by each access or that UB only becomes more conservative at the child. `protected_enforces_noalias` checks that protected mixed local/foreign access pairs only both succeed when both are reads. The spurious-read tests build a finite transition system over access, retag, and protector-release events, then compare source and target executions with and without the inserted read.

## Dependencies
The file depends on the surrounding `tree` module for `LocationState`, `Permission`, `AccessRelatedness`, `IdempotentForeignAccess`, and access transition methods. It uses `AccessKind` from the borrow tracker and the local exhaustive-test framework (`Exhaustive` and `precondition`) from `tree_borrows::exhaustive`. `FxHashSet` is pulled through the parent module imports.

## Integration points
These tests guard assumptions used by Tree Borrows implementation and optimization code, especially GC compaction and insertion of spurious reads for protected tags. Failures here indicate a semantic mismatch in permission transitions, protector behavior, or reachability modeling rather than a narrow unit-level regression.

## Risks
The tests model a single homogeneous location and intentionally encode simplified relationships between two tags, so coverage depends on the abstraction remaining faithful to production Tree Borrows. Exhaustive search can become expensive if state spaces grow. Test helpers such as `RelPosXY::rel_pair` intentionally collapse distinctions that are equivalent only for `is_foreign`, so changes that care about finer relatedness categories need careful review.

## Test/build signals
The file is compiled only under `#[cfg(test)]` and is exercised by Rust unit tests for the Miri Tree Borrows module. Strong signals include `all_read_accesses_commute`, `tree_compacting_is_sound`, `protected_enforces_noalias`, `reserved_aliased_protected_indistinguishable`, and `test_all_patterns` passing under the normal Miri test build.
