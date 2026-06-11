# Research: sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/memory-reclaim-timer-task.cpp`
- Implements periodic memory reclamation over a channel’s streams, either on published streams (monitored channels) or unpublished per-channel stream lists.
- Important symbols:
  - `_run()` locks `_channel.lock`, computes `require_consumed = _channel.monitor`, then calls `consumer_stream_reclaim_memory()` per stream.
  - Accumulates `subbuffers_reclaimed` and `pending_subbuffers_to_reclaim` for logging.
- Dependencies: consumer stream helpers, UST consumer support, URCU filtered iteration over `the_consumer_data.stream_per_chan_id_ht`, and list iteration over `_channel.streams.head`.
- Integration role:
  - Background reclaim path for continuously reclaimed channels / age-based reclaim policies.
  - Complements user-triggered reclamation tracking handled by `pending-memory-reclamation-tracker`.
- Risks:
  - Two enumeration paths depending on `monitor` must stay consistent with publication semantics.
  - Holds channel lock while locking each stream; changes to lock ordering elsewhere could deadlock.
  - Assumes `consumer_stream_reclaim_memory()` is safe under current lock scope and stream visibility model.
- Study notes:
  - The key design split is “monitored => global hash table” vs “unmonitored => channel-local list”.
  - Pending reclaim counts are only logged here; completion notifications are handled elsewhere.
