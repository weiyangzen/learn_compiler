# Research: sources/lttng-tools/src/common/consumer/consumer-channel.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-channel.hpp`
- Purpose: declares the `stream_set` iterable abstraction returned by channels for enumerating streams safely under RCU.
- Important symbols/configuration: `stream_set` owns an `lttng::urcu::scoped_rcu_read_lock`; iterator carries a union of hash-table iteration state and unpublished-list state; `filter` is optional and defaults to “all”.
- Dependencies: `<common/urcu.hpp>`, vendor `optional`, and forward declarations of `lttng_consumer_channel` / `lttng_consumer_stream`.
- Integration role: provides a C++-style range interface over the existing C data structures used by the consumer daemon.
- Risks: iterator inherits from `std::iterator`, which is deprecated in modern C++; any future toolchain cleanup will likely need a traits rewrite.
- Study notes: the header explains the iterator’s lifetime model better than the `.cpp`: the `stream_set` object itself keeps the RCU read-side critical section active for the whole iteration.
