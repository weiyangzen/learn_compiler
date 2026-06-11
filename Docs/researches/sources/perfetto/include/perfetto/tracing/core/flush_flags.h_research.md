# Research: sources/perfetto/include/perfetto/tracing/core/flush_flags.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/flush_flags.h`
Defines `FlushFlags`, a compact ABI-stable wrapper over `uint64_t` flush metadata. Important symbols are nested enums `Initiator`, `Reason`, `CloneTarget`, constructors that pack bitfields, accessors that validate unknown future values, and fixed masks/shifts marked ABI-sensitive. Dependencies are minimal; integration role is in flush callbacks and protocol metadata. Risk/study note: comments explicitly forbid renumbering/changing masks, so this is wire/IPC ABI, not just local API.
