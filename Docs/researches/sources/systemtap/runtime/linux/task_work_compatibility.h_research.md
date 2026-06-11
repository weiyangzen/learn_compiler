# Research: sources/systemtap/runtime/linux/task_work_compatibility.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/task_work_compatibility.h`
- Compatibility layer for old vs new Linux `task_work` API shapes.
- If `STAPCONF_TASK_WORK_STRUCT` is set, `stp_init_task_work()` calls `init_task_work(twork, func, NULL)`; otherwise it aliases `task_work` to `callback_head` and uses the newer 2-argument initializer.
- Defines `TWA_RESUME` fallback as `true` if absent.
- Integration role: normalizes task_work usage for the deferred workers in task_finder and related code.
- Study note: structure-name aliasing is invasive but localized to this compatibility header.
