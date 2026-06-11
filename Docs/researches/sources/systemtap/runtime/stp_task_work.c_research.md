# Research: sources/systemtap/runtime/stp_task_work.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stp_task_work.c`
Wraps kernel `task_work` APIs with compatibility shims, symbol lookup for unexported functions, and reference accounting to prevent module unload while callbacks are pending. Key symbols are `stp_task_work_init/exit`, `stp_task_work_add`, `stp_task_work_cancel`, `stp_task_work_func_done`, `stp_task_work_callbacks`, and the export/rename compatibility macros around `task_work_add` and `TASK_WORK_CANCEL_FN`. Integration role is safe deferred callback scheduling from probes/runtime code into task context. Risks: reliance on `kallsyms_lookup_name` when symbols are not exported, strict requirement that callbacks call `stp_task_work_func_done()`, and unload safety depending on atomic accounting correctness.
