# Research: sources/perfetto/src/profiling/memory/system_property.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/system_property.h`
- Purpose: declares the property manager abstraction and its RAII handle semantics.
- Important symbols/config: nested `Handle`, `SetProperty`, `SetAll`, virtual `SetAndroidProperty`, `properties_`, `alls_`.
- Dependencies/integration: STL `map`/`string`; intended to be subclassed in tests by overriding `SetAndroidProperty`.
- Risks/study notes: lifetime of behavior is tied to handle ownership; destructor asserts internal counts are back to zero, so leaking/mis-moving handles is a correctness bug.
