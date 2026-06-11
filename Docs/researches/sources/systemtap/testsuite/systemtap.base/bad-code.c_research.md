# Research: sources/systemtap/testsuite/systemtap.base/bad-code.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/bad-code.c`
- Regression fixture for missing kernel asm CFI / bad unwind/debug scenarios.
- Important symbols: `func` dereferences invalid address `0x1234`, `sigseg` exits cleanly on `SIGSEGV`, `main` installs the handler.
- Integration role: produces a controlled crash path while keeping test process outcome predictable.
- Risks/study notes: intentionally faulting code; useful for robustness tests around unwinding/error handling.
