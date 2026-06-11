# Research: sources/lttng-tools/src/common/sessiond-comm/inet.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/inet.hpp`
Public header for the IPv4 transport backend. Exposes procfs path macros, `LTTCOMM_INET_SYN_TIMEOUT_FACTOR`, exported global `lttcomm_inet_tcp_timeout`, and prototypes for all IPv4 socket operations plus `lttcomm_inet_init()`.
Integration role is to plug IPv4 into the generic sessiond communication layer declared in `sessiond-comm.hpp`. Study note: timeout units differ by API comment and usage (`network_timeout` is treated as milliseconds elsewhere; `lttcomm_inet_tcp_timeout` comment says seconds), so callers need care.
