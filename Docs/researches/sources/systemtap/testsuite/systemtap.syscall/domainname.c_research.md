# Research: sources/systemtap/testsuite/systemtap.syscall/domainname.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/domainname.c`
Covers `setdomainname` and implicitly `getdomainname`, noting that `getdomainname()` usually routes through `sys_uname()` and is therefore not asserted directly. The test deliberately avoids a successful `setdomainname` to prevent mutating host state and instead exercises bad pointer and bad length. Integration role is safety-conscious syscall coverage.
