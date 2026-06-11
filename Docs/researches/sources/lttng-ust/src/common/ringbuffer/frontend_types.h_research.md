# Research: sources/lttng-ust/src/common/ringbuffer/frontend_types.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer/frontend_types.h`
- Defines the major frontend data structures for channels, hot/cold commit counters, crash-dump ABI headers, ring-buffer state, and per-reservation private context.
- `struct lttng_crash_abi` is especially tooling-relevant: it documents offsets/lengths/stride metadata for offline crash extraction. `struct lttng_ust_ring_buffer` combines live runtime counters with embedded crash ABI data.
- Also provides helpers for channel private data access, owner ID validation, `CHAN_WARN_ON`, and context alignment.
- Risks/study notes: these layouts are performance-sensitive and concurrency-sensitive; padding/alignment attributes are deliberate; and fields like `owner_id`, `record_disabled`, and `use_creation_timestamp` affect runtime semantics across many call sites.
