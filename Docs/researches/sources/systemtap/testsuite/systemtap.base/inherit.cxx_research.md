# Research: sources/systemtap/testsuite/systemtap.base/inherit.cxx

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/inherit.cxx`
- C++ inheritance/qualified-name fixture.
- Important symbols: `point`, base `A`, derived `B`, static global `b`, and qualified accesses like `b.A::foo.x`.
- Integration role: tests member lookup when base and derived classes reuse the same identifier (`foo`).
- Study note: expected sum `10 + 42` encodes the intended field resolution.
