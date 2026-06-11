# Research: sources/lttng-tools/src/common/sessiond-comm/inet6.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/inet6.cpp`
IPv6 counterpart to `inet.cpp`, implementing `lttcomm_proto_ops` for `PF_INET6`. It mirrors the same create/bind/connect/listen/recvmsg/sendmsg/close structure, including nonblocking timed connect with `poll()`.
Dependencies and integration role are the same as IPv4, but this file notably lacks the timeout socket-option setup in `accept()` that IPv4 applies to accepted sockets. `recvmsg` also logs `"recvmsg inet"` rather than `"inet6"`, suggesting minor diagnostic inconsistency.
Risks: IPv4/IPv6 backend drift, especially accepted-socket timeout behavior; any bug fixed in one file must likely be duplicated in the other.
