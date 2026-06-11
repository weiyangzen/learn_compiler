# Research: sources/lttng-tools/include/lttng/reclaim.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/reclaim.h`
Public API for initiating user-space channel memory reclamation and tracking completion. Important symbols are the opaque `lttng_reclaim_handle`, two status enums, `lttng_reclaim_channel_memory()`, wait/get-count helpers, and destroy. Integration role is operational tooling around channel buffer pressure; comments clarify immediate reclaimed counts versus deferred pending reclaim. Risks include domain restrictions, async completion handling, and misunderstanding that completion status is distinct from the reclaim result counts.
