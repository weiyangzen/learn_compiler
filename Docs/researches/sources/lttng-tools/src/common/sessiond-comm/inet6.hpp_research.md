# Research: sources/lttng-tools/src/common/sessiond-comm/inet6.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/inet6.hpp`
Header declaring the IPv6 socket backend functions for the `lttcomm_sock` abstraction. It is thin and depends on `sessiond-comm.hpp` for shared types.
Integration role is parallel to `inet.hpp`; study note: unlike the IPv4 header, it has no exported timeout globals or init routine, so IPv6 relies purely on generic timeout handling and duplicated implementation logic in `inet6.cpp`.
