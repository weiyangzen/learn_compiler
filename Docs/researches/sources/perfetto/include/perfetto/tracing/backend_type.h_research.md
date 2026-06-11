# Research: sources/perfetto/include/perfetto/tracing/backend_type.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/backend_type.h`
Defines the `BackendType` bitmask enum for selecting tracing backends: unspecified, in-process, system, or custom. It depends only on `<stdint.h>` and is used throughout tracing initialization and data-source setup arguments. Integration role is backend selection at API boundaries. Risk is mostly semantic: these are flags, so mixed values are possible and need careful handling by factory code.
