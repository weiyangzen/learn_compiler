# Research: sources/perfetto/src/profiling/common/callstack_trie.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/callstack_trie.cc`
- Purpose: implements a global trie of interned callstacks with shared suffix structure.
- Important symbols: `CreateCallsite` overloads, `BuildInverseCallstack`, `IncrementNode`/`DecrementNode`, and `InternCodeLocation`. It interns mapping/build-id/function metadata and stores frames bottom-first despite libunwindstack delivering top-first.
- Dependencies/integration: relies on `Interner`, `unwindstack::FrameData`, and `base::StringSplitter`; downstream code uses node IDs as stable callstack intern IDs.
- Risks/study notes: node deletion is refcount-driven only if external callers use increment/decrement consistently. Frame cache equivalence is based on full interned frame data, but children lookup uses ordered `std::set` keyed on frame location.
