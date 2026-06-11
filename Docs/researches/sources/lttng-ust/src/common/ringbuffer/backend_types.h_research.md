# Research: sources/lttng-ust/src/common/ringbuffer/backend_types.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer/backend_types.h`
- Defines backend storage layouts for subbuffer pages, page indirection arrays, subbuffer IDs, per-location packet counters, per-buffer backend state, and per-channel backend state.
- ABI/binary-tooling relevance is high: these structs directly shape shared-memory layout, mmap offsets, crash-dump discoverability, and buffer metadata fields like discarded counts and timestamps.
- Important types are `lttng_ust_ring_buffer_backend_pages`, `..._subbuffer`, `..._counts`, `lttng_ust_ring_buffer_backend`, and `channel_backend`.
- Study notes: several fields are cacheline-padded or variable-length; `allocated` tracks lazy backing allocation; and `channel_backend.buf[]` is a flexible array of SHM refs to per-CPU/per-channel buffers.
