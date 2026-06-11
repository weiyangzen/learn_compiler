# Research: sources/lttng-tools/include/lttng/channel.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/channel.h`
Public channel API and data structures: `lttng_channel_attr`, `lttng_channel`, property enums/status codes, lifecycle functions, listing/enabling/disabling, and accessors for counters, timers, blocking timeout, allocation/preallocation policy, and auto-reclaim. It is a central public ABI surface for trace buffer configuration, with detailed documented validity rules for attributes like power-of-two buffer sizes. Risks/study notes: the struct is semi-public and padding-sensitive, many APIs depend on domain-specific preconditions, and some extended properties only make sense for UST/per-UID channels.
