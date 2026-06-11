# Research: sources/lttng-ust/src/common/ringbuffer-clients/metadata.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/metadata.c`
- Concrete metadata transport instantiation.
- Supplies the mode/name/type macros and includes `metadata-template.h`.
- Integration result is the `lttng_ring_buffer_metadata_client_init/exit` pair and associated transport object.
- Study note: metadata is always discard-mode in this code path.
