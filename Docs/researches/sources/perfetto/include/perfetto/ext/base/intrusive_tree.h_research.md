# Research: sources/perfetto/include/perfetto/ext/base/intrusive_tree.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/intrusive_tree.h`
Purpose: intrusive red-black tree for ordered sets/maps without per-entry allocation. Important symbols: `internal::RBNode`, `RBInsertColor`, `RBRemove`, `RBNext`, `KeyCompare`, and template `IntrusiveTree<T, Traits>` with `Insert`, `Find`, and `Remove`; traits provide `KeyType`, `GetKey`, and `NodeOffset`. Dependencies/integration: can use either `Traits::CompareKey` or fallback `std::less`. Risks/study: this is layout-sensitive intrusive code; misuse of offsets, duplicate embedded nodes, or mutating keys after insertion would break invariants.
