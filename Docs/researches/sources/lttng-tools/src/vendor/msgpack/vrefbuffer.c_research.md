# Research: sources/lttng-tools/src/vendor/msgpack/vrefbuffer.c

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/vrefbuffer.c`
- Purpose: implements a vectored/zero-copy packer sink that stores small copied chunks and large referenced buffers as `iovec` entries.
- Important symbols/config: `msgpack_vrefbuffer_init/destroy/clear`, `append_ref`, `append_copy`, `migrate`; internal chunk list backs copied data while `msgpack_iovec` array tracks emitted segments.
- Dependencies/integration/risk: integrates with packer callback for scatter/gather output. Risks are ownership/lifetime of externally referenced buffers, realloc growth paths, and the `migrate()` array-capacity condition being subtle enough to warrant close review.
