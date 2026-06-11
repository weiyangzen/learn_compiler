# Research: sources/lttng-tools/include/lttng/destruction-handle.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/destruction-handle.h`
Purpose: public async-handle API for recording-session destruction operations. Important symbols: opaque `lttng_destruction_handle`, status enum, wait/get-result/get-rotation-state/get-archive-location accessors. Dependencies: error-code API and rotation/archive-location concepts. Integration role: models session destruction as a multi-step asynchronous workflow that may trigger a final rotation; callers poll/wait then inspect outcome. Risks/study notes: API sequencing is strict: `wait_for_completion()` must succeed before result/rotation queries; “operation completed” is distinct from “operation succeeded”.
