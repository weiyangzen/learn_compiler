# Research: sources/systemtap/testsuite/systemtap.base/buildid.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/buildid.c`
- Simple build-id/symbol fixture with optional compilation modes controlled by `ONLY_MAIN` and `NO_MAIN`.
- Important symbols: `foo`, `main`, and local label `label`.
- Integration role: supports tests that need either just the function body, just main, or both, likely around build-id handling and symbol lookup.
- Study note: CPP guards make this one source serve multiple binary layouts.
