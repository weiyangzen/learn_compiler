# Research: sources/systemtap/testsuite/systemtap.syscall/getsockopt.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/getsockopt.c`
Covers `getsockopt` on a bound stream socket, including invalid fd/non-socket/bad optval pointer/bad optlen pointer, unsupported level/option combinations, and one valid `SO_OOBINLINE` query. Integration role is decoding `SOL_SOCKET`, `SOL_IP`, `SOL_UDP`, and option names. Risk is some errno values can vary by kernel, hence the careful choices.
