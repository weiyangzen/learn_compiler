# Research: sources/systemtap/runtime/linux/debug.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/debug.h`
Purpose: declares debug/logging macros layered over `_stp_dbug()` and `printk()`. Key symbols/deps: always-on `_dbug` and `errk`, optional families `dbug_trans`, `dbug_otf`, `dbug_uprobes`, `dbug_unwind`, `dbug_task`, `dbug_task_vma`, `dbug_sym`, `dbug_tp` gated by compile-time `DEBUG_*`. Integration/risk/study: macro-only instrumentation surface; debug activation is controlled externally with translator/compiler defines.
