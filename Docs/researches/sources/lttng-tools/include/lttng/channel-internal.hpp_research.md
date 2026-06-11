# Research: sources/lttng-tools/include/lttng/channel-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/channel-internal.hpp`
Internal representation and wire format for channels: `lttng_channel_extended` and packed `lttng_channel_comm` carry counters, timers, blocking timeout, allocation/preallocation policy, and optional watchdog/auto-reclaim fields. Important helpers create/copy/serialize channels and set default extended attributes. This header is ABI/binary-tooling significant because it defines packed communication layout and optional-field encoding.
