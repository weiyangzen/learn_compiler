# Research: sources/systemtap/runtime/linux/autoconf-pde_data.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-pde_data.c`
Purpose: detects `pde_data(const struct inode *)`. Key symbols/deps: `<linux/proc_fs.h>`, commit note about moving proc entry data to `inode->i_private`. Integration/risk/study: used in procfs compatibility code.
