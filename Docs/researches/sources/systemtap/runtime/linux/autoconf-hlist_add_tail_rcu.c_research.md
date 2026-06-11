# Research: sources/systemtap/runtime/linux/autoconf-hlist_add_tail_rcu.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-hlist_add_tail_rcu.c`
Purpose: checks whether `hlist_add_tail_rcu()` exists. Key symbols/deps: `<linux/rculist.h>`, `foo(struct hlist_node *, struct hlist_head *)`. Integration/risk/study: gates RCU list insertion helpers in compatibility code; pure presence probe.
