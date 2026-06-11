# Research: sources/perfetto/src/profiling/common/interner.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/interner.h`
- Purpose: generic refcounted interning container that returns compact handle objects.
- Important symbols: `Interner<T>::Intern`, nested `Entry`, nested RAII handle `Interned`, and `entry_count_for_testing`. IDs start at `1` and are assigned only on first insertion.
- Dependencies/integration: requires `std::hash<T>` and `operator==` for `T`; heavily reused by callstack/mapping/frame interners.
- Risks/study notes: interned handle comparison is pointer-based, not value-based, which is fine because equal values share one entry. The free `swap` helper appears to take handles by value, so it is not a normal ADL swap implementation for lvalues; copy-and-swap assignment still works because member `swap(*this, other)` resolves via friendship and temporary copies.
