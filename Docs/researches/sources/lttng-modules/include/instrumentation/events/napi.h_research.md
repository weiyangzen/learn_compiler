# Research: sources/lttng-modules/include/instrumentation/events/napi.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/napi.h`
- Purpose: Captures NAPI poll activity.
- Important symbols/configuration: Single `napi_poll` event, with pre-4.8 kernels logging only the `napi` pointer and device name, and newer kernels also logging `work` and `budget`.
- Dependencies/integration: Uses `struct napi_struct` and `struct net_device`; includes a fallback device string `"(no_device)"`.
- Risks/study notes: Simple file, but payload richness depends on kernel version, so comparisons across traces need that context.
