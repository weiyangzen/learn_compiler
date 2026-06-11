# Research: sources/lttng-modules/include/ringbuffer/backend_types.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/backend_types.h`
Backend storage layout for pages, subbuffers, counters, per-buffer backend state, and channel backend state. It is the structural counterpart to the backend algorithms.
Important symbols are `lttng_kernel_ring_buffer_backend_pages`, `lttng_kernel_ring_buffer_backend`, and `channel_backend`, including embedded CPU hotplug notifiers/nodes gated on kernel version. Dependencies include kernel-version/cpuhotplug wrappers and `ringbuffer/config`-visible types. Study note: `channel_backend` owns a copied `config` to survive client module unload, which is an important lifetime decision.
