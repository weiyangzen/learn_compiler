# Research: sources/systemtap/runtime/linux/autoconf-set_fs.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-set_fs.c`
Purpose: checks availability of `get_fs()` / `set_fs()` and `KERNEL_DS` / `USER_DS`. Key symbols/deps: `<linux/uaccess.h>`, simple save/swap/restore sequence. Integration/risk/study: critical because later kernels removed `set_fs`; `loc2c-runtime.h` adapts around this.
