# Research: sources/lttng-tools/src/common/consumer/consumer-channel.cpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-channel.cpp`
- Purpose: implements `lttng::consumer::stream_set`, an iterable view over a channel’s streams spanning two storage domains: published streams in the global hash table and unpublished streams still on the per-channel list.
- Important symbols/configuration: `stream_set::filter` limits iteration to `PUBLISHED` or `UNPUBLISHED`; iterator state is split by `_phase_t`; `operator*()` maps either hash-table nodes or list nodes back to `lttng_consumer_stream`.
- Dependencies: uses global `the_consumer_data.stream_per_chan_id_ht`, liburcu list primitives, and `container_of` helpers from internal utilities.
- Integration role: gives channel code a unified forward-iterator abstraction without forcing callers to understand whether a stream is already published globally or still pending on the channel list.
- Risks: correctness depends on caller-held locks plus the internal RCU read lock from `stream_set`; invalid use outside the documented locking discipline could race with stream publication/deletion.
- Study notes: start at `lttng_consumer_channel::get_streams()`; the two-phase iterator is the key idea, not the wrapper itself.
