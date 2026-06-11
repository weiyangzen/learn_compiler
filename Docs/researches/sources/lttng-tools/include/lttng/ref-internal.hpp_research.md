# Research: sources/lttng-tools/include/lttng/ref-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/ref-internal.hpp`
Tiny internal non-thread-safe reference-count helper. `lttng_ref` stores a count and release callback, with inline init/get/put using `LTTNG_ASSERT` and `caa_unlikely` for overflow/underflow checks. It depends on URCU headers only for branch prediction helpers, not atomic synchronization. Major risk is explicit in the header comment: this is not safe for concurrent refcount mutation.
