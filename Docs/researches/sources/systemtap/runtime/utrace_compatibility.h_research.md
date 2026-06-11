# Research: sources/systemtap/runtime/utrace_compatibility.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/utrace_compatibility.h`
- Purpose: compatibility adapter over shifting utrace APIs.
- Important symbols: aliases `utrace_engine`, `UTRACE_ATTACH_ATOMIC` fallback, emulated `enum utrace_resume_action`, and wrapper functions `utrace_attach_task()`, `utrace_control()`, `utrace_set_events()`, `utrace_engine_put()`, `utrace_barrier()`.
- Dependencies/config: depends on `<linux/utrace.h>` and whether old/new symbols like `UTRACE_ACTION_RESUME` or `UTRACE_HIDE_EVENT` are present.
- Integration role: lets older utrace-based probe code compile against multiple kernel utrace variants.
- Risks/study notes: much of this is thin shimming over legacy APIs; behavioral parity is limited, especially where wrappers return no-ops.
