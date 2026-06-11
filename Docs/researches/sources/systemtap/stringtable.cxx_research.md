# Research: sources/systemtap/stringtable.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/stringtable.cxx`
- Purpose: implementation file for interned strings, but almost all interning logic is currently compiled out by `#if 0 && defined(HAVE_BOOST_UTILITY_STRING_REF_HPP)`.
- Important symbols/config:
  - Disabled path defines `stringtable_t`, `chartable[256]`, and `interned_string::intern(...)` overloads.
  - Comments cite `PR32788`: parallelization conflicts with the shared string interning table, so the feature is effectively disabled.
  - Optional tunables inside disabled code: `INTERNED_STRING_CUSTOM_HASH`, `INTERNED_STRING_FIND_MEMMEM`, `INTERNED_STRING_INSTRUMENT`.
- Dependencies:
  - `stringtable.h` API, `stap-probe.h` for `PROBE2`, `unordered_set`, `mutex`.
  - Disabled implementation also depends on Boost `string_ref`.
- Integration role:
  - In the current build shape, this file contributes little or nothing unless the preprocessor guard is changed.
  - It documents the intended persistent-storage model for `interned_string`: string data lives for the whole process lifetime.
- Risks:
  - If the guard were re-enabled, the global table and char cache would become shared mutable state; the commented-out locking shows known concurrency concerns.
  - Disabled code can rot relative to the fallback implementation in the header.
- Study notes:
  - Treat this file as historical/experimental context. The active behavior for `interned_string` is in the fallback branch of `stringtable.h`, not here.
