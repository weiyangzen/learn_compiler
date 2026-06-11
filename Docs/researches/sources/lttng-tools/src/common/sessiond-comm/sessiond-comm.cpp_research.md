# Research: sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.cpp`
Implements generic socket creation/allocation helpers, URI-to-socket conversion, timeout option setters, port getters/setters, environment-based network-timeout initialization, and readable return-code conversion. It binds domain-specific creators through `net_families[]` and provides `lttcomm_alloc_relayd_sock()` for relay connections.
Important symbols are `NETWORK_TIMEOUT_ENV`, `network_timeout`, `lttcomm_create_sock()`, `lttcomm_alloc_sock_from_uri()`, `lttcomm_populate_sock_from_open_socket()`, and the `lttng::consumerd::commands::exceptions::error` constructor.
Integration role is the center of the transport abstraction for IPv4/IPv6 sockets and relayd sockets. Risks: `net_families[domain]` assumes enum-to-array index stability, only TCP URIs are accepted here, and `lttcomm_populate_sock_from_open_socket()` creates then swaps a temporary FD-driven socket object, so misuse of ops/fd lifetime would be subtle.
