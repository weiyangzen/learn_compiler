# Research: sources/lttng-modules/include/instrumentation/events/module.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/module.h`
- Purpose: Tracks kernel module load/free, refcount get/put, and module autoload requests.
- Important symbols/configuration: Special `TRACE_SYSTEM` handling only under `CREATE_TRACE_POINTS` avoids `linux/module.h` redefining the system during `define_trace.h` processing; includes enum `taint` for module taint flags.
- Dependencies/integration: Only active under `CONFIG_MODULES`, with refcount events further gated by `CONFIG_MODULE_UNLOAD`; reads `mod->taints`, `mod->name`, and `atomic_read(&mod->refcnt)`.
- Risks/study notes: The `TRACE_SYSTEM` guard is the notable implementation trick here; this file is a good example of working around recursive include/trace generation interactions.
