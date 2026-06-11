# Research: sources/systemtap/testsuite/systemtap.syscall/mq.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/mq.c`
Comprehensive POSIX message queue fixture spanning `mq_open`, `mq_getsetattr`, `mq_notify`, `mq_send`/`mq_timedsend`, `mq_receive`/`mq_timedreceive`, `mq_close`, and `mq_unlink`. It performs a real queue round-trip with notification, then a wide invalid-argument matrix, sometimes resorting to raw syscalls because glibc wrappers segfault on bad descriptors/timespecs. Study notes: this file is strong coverage for struct `mq_attr`, `sigevent`, and timeout ABI formatting.
