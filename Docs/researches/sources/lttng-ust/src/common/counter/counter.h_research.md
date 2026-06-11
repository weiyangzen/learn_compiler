# Research: sources/lttng-ust/src/common/counter/counter.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/counter.h`
Purpose: hidden public header for the internal counter library. It exposes creation, destruction, SHM attach/query, readiness, read/aggregate, and clear functions with hidden visibility. Integration role is the stable interface consumed by counter clients and likely other internal modules. Study note: the API separates config (`lib_counter_config`) from instance state (`lib_counter`) consistently.
