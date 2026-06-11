# Research: sources/lttng-ust/src/common/ringbuffer/ringbuffer-config.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/ringbuffer-config.h`
- Purpose: defines the ring-buffer configuration contract and callback ABI used by clients and slow-path control code.
- Important symbols: `struct lttng_ust_ring_buffer_client_cb`, `struct lttng_ust_ring_buffer_config`, allocation/sync/mode/output/backend/wakeup enums, reservation flags, and `lib_ring_buffer_check_config()`.
- Dependencies/configuration: depends on public UST headers for compiler/tracer types and exposes callback signatures that other ringbuffer code assumes are constant and inline-optimizable.
- Integration role: central declarative configuration object passed into channel creation and embedded in channel/backend state; also carries `client_type`/`cb_ptr` for cross-address-space consumer callback lookup.
- Risks: ABI-sensitive structure layout and enum choices; invalid config pairings are only minimally validated here; callbacks are mandatory for correctness, especially clock read and header sizing.
- Study notes: the comments explaining `alloc`/`sync` pairings and wakeup modes are the best map for why the frontend branches so heavily on configuration.
