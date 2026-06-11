# Research: sources/lttng-ust/src/common/ringbuffer-clients/clients.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/clients.c`
- Registers and unregisters all built-in ring-buffer client transports.
- `lttng_ust_ring_buffer_clients_init()` calls each client init in a fixed order; `..._exit()` unwinds in reverse order.
- Integration role is startup/teardown orchestration for metadata plus overwrite/discard x per-CPU/per-channel x RT/non-RT transport variants.
- Study note: the order matters because transport registration is global and symmetric teardown is expected.
