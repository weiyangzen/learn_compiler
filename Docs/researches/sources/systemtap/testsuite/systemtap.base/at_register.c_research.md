# Research: sources/systemtap/testsuite/systemtap.base/at_register.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/at_register.c`
- Minimal program calling `getpid()` and storing to a local `pid_t`.
- Integration role: target for `@register` or local-variable/register-location tests.
- Dependencies: `unistd.h`; actual runtime effect is just a simple syscall wrapper.
