# Research: sources/perfetto/src/profiling/common/callstack_trie.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/callstack_trie.h`
- Purpose: declares callstack trie data structures plus `Mapping` and `Frame` value types.
- Important symbols: `Mapping` and `Frame` ordering/equality, nested `GlobalCallstackTrie::Node`, `ClearTrie`, and root node initialization with ID 1. Comments document the inverted tree layout and trace-processor dependency on root callsite ID being exactly `1`.
- Dependencies/integration: uses `unwindstack`, `Interner`, and custom `std::hash` specializations at file end so `Mapping`/`Frame` can be interned in unordered containers.
- Risks/study notes: `ClearTrie()` is explicitly incompatible with external node refcounting. Root ID as ABI-like contract is important: changing initialization order would break downstream parsing assumptions.
