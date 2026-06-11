# Research: sources/lttng-ust/include/lttng/ust-ctl.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-ctl.h`
Purpose: large public control/consumer API layered on top of `ust-abi.h`. Important symbols include socket-path constants derived from the ABI major, sessiond-facing object creation/enable/filter/context APIs, consumer channel/stream APIs, metadata and packet IO, subbuffer iterators and fixup helpers, notification/registration receive-reply functions, counter-management APIs, and `lttng_ust_ctl_get_version()`. Integration role is the main library boundary for sessiond and consumerd; risks are broad ownership/lifetime contracts, ABI sensitivity of packed/public structs, and many APIs that must be paired correctly with release/destroy calls.
