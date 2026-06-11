# Research: sources/lttng-tools/include/lttng/reclaim-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/reclaim-internal.hpp`
Internal packed reply structs for channel memory reclamation, a newer API. `lttng_reclaim_channel_memory_return` reports immediate reclaimed and pending sub-buffer counts, and `lttng_reclaim_channel_memory_async_completion` carries final async status from sessiond. Dependencies on `lttng/domain.h`, `lttng/lttng.h`, and packing macros indicate protocol-level use. Study note: this split reply design explains why the public reclaim API returns a handle and supports waiting for completion.
