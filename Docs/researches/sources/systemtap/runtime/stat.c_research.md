# Research: sources/systemtap/runtime/stat.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stat.c`
Implements `Stat` lifecycle and per-CPU aggregation on top of `stat-common.c`. Important symbols are `_stp_stat_init` (variadic tag parser for histogram/stat-op setup), `_stp_stat_add`, `_stp_stat_get`, `_stp_stat_clear`, `_stp_stat_del`, plus runtime hooks like `_stp_stat_alloc`, `_stp_stat_per_cpu_ptr`, `STAT_LOCK`, and `for_each_possible_cpu`. Integration role is global/per-CPU statistical state used by translated scripts; risks are tag-driven constructor misuse, reading while probes are active yielding approximate results, and variance aggregation assuming nonzero counts (`agg->count - 1`) with no explicit zero-count guard visible here.
