# Research: sources/systemtap/testsuite/systemtap.base/cxxclass.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/cxxclass.cxx`
- Rich C++ SDT fixture around constructor, method, destructor, references, and stack locals.
- Important symbols: `ProbeClass`, probes `_test_:cons/meth/dest/call/call2/main_enter/main_exit`, and reference member `int& ref`.
- Integration role: tests C++ object lifetime, method scopes, reference semantics, and probe argument capture.
- Risks/study notes: copying `name` into a stack buffer before probing ensures a concrete char array local is available.
