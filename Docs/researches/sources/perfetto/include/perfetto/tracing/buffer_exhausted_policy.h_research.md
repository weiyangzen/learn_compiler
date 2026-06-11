# Research: sources/perfetto/include/perfetto/tracing/buffer_exhausted_policy.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/buffer_exhausted_policy.h`
Defines how trace writers behave when shared-memory buffer chunks run out: stall, drop, or stall-then-drop. It has no dependencies and is integrated by `DataSource` policies and likely tracing initialization/config. Risk is operational: each policy trades correctness/latency/data loss differently, and `kDefault` is only a deprecated alias to `kStall`.
