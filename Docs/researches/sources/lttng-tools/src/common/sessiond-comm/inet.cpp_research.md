# Research: sources/lttng-tools/src/common/sessiond-comm/inet.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/inet.cpp`
Implements IPv4 socket operations behind `lttcomm_proto_ops`: create, bind, connect, accept, listen, recvmsg, sendmsg, close, and timeout initialization. `connect_with_timeout()` uses nonblocking `connect()`, `poll()`, `CLOCK_MONOTONIC`, and `timespec_to_ms()`/`timespec_abs_diff()` to enforce an application-level timeout.
Important dependencies are `sessiond-comm.hpp`, `common/time.hpp`, `common/compat/time.hpp`, `common/common.hpp`, and environment-driven `lttcomm_get_network_timeout()`. `lttcomm_inet_init()` derives a default TCP timeout from `/proc/sys/net/ipv4/tcp_syn_retries` and `/proc/sys/net/ipv4/tcp_fin_timeout`.
Integration role is the IPv4 transport backend for the generic `lttcomm_sock` abstraction. Risks: partial-read semantics in `recvmsg` are special-cased differently for blocking vs `MSG_DONTWAIT`, error paths close sockets aggressively, and procfs-derived timeout heuristics are approximate Linux-specific behavior.
