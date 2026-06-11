# Research: sources/systemtap/testsuite/systemtap.syscall/ioctl.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/ioctl.c`
Very small generic `ioctl` coverage using `/dev/net/tun` and `TUNGETFEATURES`. It tests a nominal call plus bad fd, invalid request, and bad arg pointer. Integration role is generic ioctl-number tracing rather than decoding specific ioctl payloads.
