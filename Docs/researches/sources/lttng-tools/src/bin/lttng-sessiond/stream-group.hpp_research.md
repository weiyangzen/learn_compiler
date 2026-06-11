# Research: sources/lttng-tools/src/bin/lttng-sessiond/stream-group.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/stream-group.hpp`
Template abstraction for a consumer-facing group of streams backing one channel, parameterized by domain-specific handle type. It provides nested `stream`, `add_stream()`, `_add_stream()`, iteration/storage via `std::vector<std::unique_ptr<stream>>`, and immutable `consumer_key()`. Integration role: unifies per-CPU and per-channel stream handling across domains while keeping tracer-side group handles outside the object. Study note: derived classes are expected to extend `stream` with extra housekeeping rather than change grouping semantics.
