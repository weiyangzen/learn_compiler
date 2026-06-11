# Research: sources/lttng-tools/include/lttng/event-rule/user-tracepoint.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/user-tracepoint.h`
Purpose: public API for LTTng user-space tracepoint event rules. Important symbols: constructor; get/set for name pattern, filter, log-level rule; exclusion add/count/index APIs. Dependencies: base event-rule API, domain/event/log-level-rule APIs. Integration role: primary public matcher for UST tracepoints, including exclusion-based refinement not present in kernel tracepoint rules. Risks/study notes: exclusions are UST-specific in this visible subset; callers need to manage two parallel name constraints: positive pattern plus exclusion list.
