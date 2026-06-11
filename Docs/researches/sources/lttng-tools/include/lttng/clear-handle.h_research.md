# Research: sources/lttng-tools/include/lttng/clear-handle.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/clear-handle.h`
Public opaque handle for asynchronous session-clearing operations, with wait/get-result/destroy functions and status enums. It models a two-step flow: initiate elsewhere, then block/poll and fetch final `lttng_error_code`. Integration role is async control-plane coordination; risk is misuse before completion because result retrieval explicitly depends on a prior successful wait.
