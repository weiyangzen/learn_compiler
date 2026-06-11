# Research: sources/systemtap/runtime/linux/autoconf-oneachcpu-retry.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-oneachcpu-retry.c`
Purpose: checks older `on_each_cpu()` form with a `retry` parameter. Key symbols/deps: includes arch/header workarounds, then calls `on_each_cpu(no_op, NULL, 0, 0)`. Integration/risk/study: reflects historic header hygiene problems and SMP API churn.
