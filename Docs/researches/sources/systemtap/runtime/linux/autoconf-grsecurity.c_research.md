# Research: sources/systemtap/runtime/linux/autoconf-grsecurity.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-grsecurity.c`
Purpose: checks for PaX/grsecurity-altered `struct module` layout exposing split RX/RW size fields. Key symbols/deps: `t->init_size_rw`, `init_size_rx`, `core_size_rw`, `core_size_rx` from `<linux/module.h>`. Integration/risk/study: affects module memory accounting/printing paths; risk is distro patch divergence rather than upstream kernel versioning.
