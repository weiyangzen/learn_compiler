# Research: sources/lttng-tools/src/common/lttng-kernel.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lttng-kernel.hpp`
- Purpose: defines the current userspace/kernel ABI surface copied from `lttng-modules`, including enums and packed structs for channels, events, probes, counters, syscall filters, notifier payloads, and session metadata.
- Important symbols: enums like `lttng_kernel_abi_instrumentation`, `*_context_type`, `*_syscall_*`, `*_tracker_type`; packed structs such as `lttng_kernel_abi_event`, `_channel`, `_syscall`, `_counter_conf`, `_event_notifier`, `_session_name`, `_session_creation_time`, and many others.
- Dependencies/integration: includes public LTTng constants/events plus `LTTNG_PACKED` from `macros.hpp`; this header is central ABI contract material shared with kernel control paths and ioctl-style marshaling.
- Risks/study notes: every field size, enum value, padding array, and `LTTNG_PACKED` marker is ABI-critical; this is the highest-sensitivity file in the set for binary compatibility and backward/forward interoperability.
