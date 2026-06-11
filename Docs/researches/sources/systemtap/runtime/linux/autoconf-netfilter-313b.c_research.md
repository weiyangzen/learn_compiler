# Research: sources/systemtap/runtime/linux/autoconf-netfilter-313b.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-netfilter-313b.c`
Purpose: checks one netfilter hook callback shape used by some 3.10/RHEL backports: `(ops, skb, nf_in, nf_out, state)`. Key symbols/deps: `<linux/netfilter.h>`, `struct nf_hook_ops netfilter_ops = { .hook = new_style_hook }`. Integration/risk/study: specifically handles vendor backport drift, not just upstream versions.
