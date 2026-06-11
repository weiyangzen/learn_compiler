# Research: sources/systemtap/testsuite/systemtap.syscall/openclose.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/openclose.c`
Extensive open-family coverage for `creat`, `open`, `openat`, and `close`, with `GLIBC_SUPPORT` and a custom `__open` wrapper for glibc 2.26+ where `open()` may route to `openat()`. It tests many flag/mode combinations, success/failure cases, bad path pointers, invalid flags, and close-on-invalid-fd behavior. Integration role is especially important for wrapper substitution and open-flag pretty-printing across libc versions.
