# Research: sources/systemtap/testsuite/systemtap.pass1-4/debugtypes.cxx

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.pass1-4/debugtypes.cxx`
Minimal C++ binary for debug-type coverage: two structs (`s1`, `s2`) hold the same fields in opposite order to force distinct layout/debug info, globals `S1`/`S2` ensure materialization, and `func1`/`func2` read member `i` through typed pointers. Integration role is likely pass1-4/type-debug tests rather than runtime logic. Study the ABI angle: field order changes padding/alignment, so this is useful for checking DWARF/type decoding rather than computation correctness.
