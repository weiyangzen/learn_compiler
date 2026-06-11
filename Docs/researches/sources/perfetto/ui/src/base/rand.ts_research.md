# Research: sources/perfetto/ui/src/base/rand.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/rand.ts`
Purpose: deterministic pseudo-random generator matching C++ `minstd_rand0`-style behavior for reproducible tests/data. Important symbols: `RandState`, global fallback state, `pseudoRand()`, and fixed LCG constants. Integration role: used by tests such as resizable buffer merge validation. Risk: comment says “Match C++ minstd_rand0” but `INCREMENT = 1` differs from the classic zero-increment Park-Miller form, so compatibility should be treated as project-local, not assumed external parity.
