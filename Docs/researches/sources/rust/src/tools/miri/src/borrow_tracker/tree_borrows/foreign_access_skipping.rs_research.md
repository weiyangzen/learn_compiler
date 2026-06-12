# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/foreign_access_skipping.rs

## Purpose

`foreign_access_skipping.rs` defines the optimization summary used to avoid traversing Tree Borrows subtrees when a repeated foreign access is known to be idempotent. It formalizes the "strongest idempotent foreign access" value stored in each location state and node default.

## Important APIs/data structures

- `IdempotentForeignAccess` has ordered variants `None < Read < Write`.
- `can_skip_foreign_access()` decides whether an upcoming foreign access can skip a whole subtree.
- `record_new()` updates the stored summary after local or foreign accesses.
- `is_local()` and `is_foreign()` distinguish local reset from foreign summaries.
- `from_foreign()` maps an `AccessKind` to a foreign-access summary.
- `from_acc_and_rel()` combines `AccessKind` and `AccessRelatedness`.
- `ensure_no_stronger_than()` weakens a summary after retag insertion to restore tree invariants.

## Control flow

Foreign reads and writes strengthen the summary to the maximum of the current and just-performed foreign access. Local accesses reset it to `None`. Traversal code compares the next foreign access to the stored summary; if the next access is no stronger than the summary, the node and its entire subtree can be skipped. Retagging can insert children with weaker summaries, so parents are weakened bottom-up until the invariant is restored.

## Dependencies

The file depends on `AccessKind` and `tree::AccessRelatedness`. It is used by `perms.rs` to compute the strongest idempotent access for each permission and by `tree.rs` to store, update, and consult these summaries.

## Integration points

`LocationState::skip_if_known_noop` and `record_new_access` in `tree.rs` are the main consumers. `Tree::new_child` and `update_idempotent_foreign_access_after_retag` maintain the parent/child invariant after retags. Permission exhaustive tests validate that permission-derived summaries are conservative.

## Risks

The enum order is semantically meaningful and must remain `None < Read < Write`. A summary that is too strong can skip necessary state transitions and become unsound; a summary that is too weak is correct but slower. Retag paths are especially risky because they insert a child without applying a normal foreign-access traversal to every outside location.

## Test/build signals

Signals include the local `test_order` unit test plus exhaustive permission tests such as SIFA correctness, idempotent transitions, and foreign-read-after-foreign-write behavior. Performance-sensitive Tree Borrows tests should show fewer repeated full-subtree traversals without changing UB outcomes.
