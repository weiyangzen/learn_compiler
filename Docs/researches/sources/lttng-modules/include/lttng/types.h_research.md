# Research: sources/lttng-modules/include/lttng/types.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/types.h`
Staged type/export helper header reused during tracepoint metadata generation. It includes core event/tracer headers once, but intentionally leaves stage macros re-runnable on repeated inclusion.
Visible functionality is only under `STAGE_EXPORT_ENUMS` and `STAGE_EXPORT_TYPES`, where it emits enum entry arrays and named type descriptions. Integration role is code-generation support; risk is macro-stage misuse, since normal inclusion does almost nothing beyond the guarded base includes.
