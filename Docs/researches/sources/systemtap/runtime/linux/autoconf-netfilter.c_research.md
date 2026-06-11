# Research: sources/systemtap/runtime/linux/autoconf-netfilter.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-netfilter.c`
Purpose: checks the older “new style” netfilter hook signature `(const struct nf_hook_ops *, skb, in, out, okfn)`. Key symbols/deps: `<linux/netfilter.h>`, `netfilter_ops.hook`. Integration/risk/study: together with later probes, this lets runtime generate the right callback type.
