# Research: sources/systemtap/testsuite/systemtap.base/cast-scope.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/cast-scope.cxx`
- C++ SDT fixture using a small class and probes around method/statement boundaries.
- Important symbols: `sClass`, `length(const sClass&)`, probes `cast-scope:length`, `dummy`, `dummy2`.
- Integration role: tests cast/scope resolution for C++ references/objects near static markers.
- Study note: `STAP_PROBE1(..., &str)` makes the address of a reference-bound object observable.
