# Research: sources/systemtap/testsuite/systemtap.syscall/pipe.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pipe.c`
Simple coverage for `pipe` and `pipe2`, including `pipe2(..., 0)` to distinguish it from `pipe`, plus `O_CLOEXEC`, `O_NONBLOCK`, bad array pointer, and invalid flags. Integration role is fd-array/result formatting and flag decoding. Very little logic beyond setup.
