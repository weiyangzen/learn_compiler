# Research: sources/systemtap/testsuite/systemtap.base/sdt.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt.c`
- Comprehensive SDT arity fixture defining probe call sites from 0 to 10 arguments, optionally 11/12 if supported by the header.
- Important symbols: `call0`..`call10`, conditional `call11/call12`, global `my_global_var`, and many probe names `mark_a`..`mark_j`.
- Integration role: core validation target for user-space static marker argument encoding and decoding.
- Risks/study notes: CPP check uses `#ifdef STAP_PROBE12` but also defines `STAP_PROBE11`/`12` usage, so header capabilities drive coverage.
