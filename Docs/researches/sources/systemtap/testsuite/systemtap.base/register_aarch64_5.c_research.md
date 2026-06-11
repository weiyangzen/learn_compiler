# Research: sources/systemtap/testsuite/systemtap.base/register_aarch64_5.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/register_aarch64_5.c`
- Same pattern targeting `x29` (frame pointer register on AArch64).
- Integration role: tests capture of a special-purpose callee-saved register.
- Risks/study notes: writing `x29` may interact with compiler frame assumptions more than low-numbered temporaries.
