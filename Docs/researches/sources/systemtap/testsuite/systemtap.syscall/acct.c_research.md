# Research: sources/systemtap/testsuite/systemtap.syscall/acct.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/acct.c`
Minimal `acct(2)` coverage: locks memory with `mlockall`, calls `acct("foobar")`, then an invalid pointer variant. The role is validating syscall argument capture, especially pathname pretty-printing and fault handling. Risks are limited, though accounting syscalls are permission-sensitive and intentionally expected to fail.
