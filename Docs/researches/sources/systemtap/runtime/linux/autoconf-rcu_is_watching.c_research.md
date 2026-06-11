# Research: sources/systemtap/runtime/linux/autoconf-rcu_is_watching.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-rcu_is_watching.c`
Purpose: detects `rcu_is_watching()` for suppressing RCU-unsafe probes in idle context. Key symbols/deps: `<linux/rcupdate.h>`, stub `_stp_runtime_get_context()`. Integration/risk/study: directly relevant to runtime safety in idle/NMI-like contexts.
