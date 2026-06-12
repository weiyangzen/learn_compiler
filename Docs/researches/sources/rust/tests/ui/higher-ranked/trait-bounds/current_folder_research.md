# Folder Research: sources/rust/tests/ui/higher-ranked/trait-bounds

Derived from accepted per-file research for learn_compiler subset B.

- direct_file_count: 55
- recursive_file_count: 79
- direct_child_folder_count: 1

## Direct Files
- sources/rust/tests/ui/higher-ranked/trait-bounds/complex.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/due-to-where-clause.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/fn-ptr.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/future.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hang-on-deeply-nested-dyn.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/higher-trait-bounds-ice-60218.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-binder-levels-in-object-types.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-cache-issue-54302.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-conflate-regions.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-debruijn-in-receiver.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-debruijn-object-types-in-closures.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-doesnt-borrow-self-1.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-doesnt-borrow-self-2.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-exists-forall-fn.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-exists-forall-trait-contravariant.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-exists-forall-trait-covariant.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-exists-forall-trait-invariant.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-fn-like-trait-object.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-fn-like-trait.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-higher-ranker-supertraits-transitive.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-higher-ranker-supertraits.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-identity-fn-borrows.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-just-for-static.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-malformed-lifetime-generics.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-opt-in-copy.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-parse.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-perfect-forwarding.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-precedence-of-plus-where-clause.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-precedence-of-plus.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-resolve-lifetime.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-trait-object-paren-notation.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-trait-object-passed-to-closure.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-type-outlives.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-unboxed-closure-trait.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-wrong-kind.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-100689.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-102899.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-36139-normalize-closure-sig.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-39292.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-42114.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-43623.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-46989.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-57639.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-58451.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-59311.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-60283.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-62203-hrtb-ice.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-88446.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-88586-hr-self-outlives-in-trait-def.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-90177.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-95034.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/issue-95230.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/rigid-equate-projections-in-higher-ranked-fn-signature.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/span-bug-issue-121597.rs
- sources/rust/tests/ui/higher-ranked/trait-bounds/trivial-does-not-hold.rs

## Child Folders
- normalize-under-binder
