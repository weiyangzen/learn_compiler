# Research: sources/systemtap/runtime/linux/autoconf-netfilter-4_4.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-netfilter-4_4.c`
Purpose: detects the v4.4-era hook signature `(void *priv, struct sk_buff *, const struct nf_hook_state *)` and loss of `owner`. Key symbols/deps: `even_newer_style_hook`, `struct nf_hook_ops`. Integration/risk/study: critical for modern hook registration code.
