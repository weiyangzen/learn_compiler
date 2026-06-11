# Research: sources/systemtap/testsuite/systemtap.syscall/accept.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/accept.c`
Syscall coverage driver for `accept`, with comments acknowledging libc may route to `accept4`. It creates invalid-FD, non-socket, and malformed-argument cases around an `AF_INET` socket plus `/dev/null`, and the `//staptest//` regexes encode expected argument pretty-printing and errno mapping. Study notes: portable behavior depends on libc substitution and architecture-specific formatting, which is why patterns allow both `accept` and `accept4`.
