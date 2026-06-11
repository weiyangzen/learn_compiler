# Research: sources/perfetto/src/base/no_destructor_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/no_destructor_unittest.cc`
- Purpose: validates `NoDestructor<T>` lifetime behavior.
- Important symbols: `SetFlagOnDestruct`, `NonTrivial`.
- Dependencies: `no_destructor.h`, vectors, unique_ptr, gTest.
- Integration role: ensures wrapped objects skip automatic destruction and still support non-trivial constructors/member access.
- Risks/coverage gaps: manual destructor call in test is specifically to placate leak sanitizer, not normal usage guidance.
- Study notes: confirms `ref()` exposes mutable underlying object.
