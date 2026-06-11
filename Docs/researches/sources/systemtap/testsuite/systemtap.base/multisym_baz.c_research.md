# Research: sources/systemtap/testsuite/systemtap.base/multisym_baz.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/multisym_baz.c`
- TU defining static `foo` and exported `bar`.
- Integration role: half of a multiple-same-symbol-name test across objects/files.
- Study note: local static `foo` may intentionally collide in name with another TU’s exported `foo`.
