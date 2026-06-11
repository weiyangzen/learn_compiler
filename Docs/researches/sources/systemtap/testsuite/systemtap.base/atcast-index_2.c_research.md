# Research: sources/systemtap/testsuite/systemtap.base/atcast-index_2.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/atcast-index_2.c`
- Same pattern as `_1.c` but with a larger array and two writes (`arr[2]`, `arr[4]`).
- Integration role: adds another index/value case for cast/index evaluation tests.
- Study note: size field remains `2`, so value vs bounds semantics may be deliberately decoupled.
