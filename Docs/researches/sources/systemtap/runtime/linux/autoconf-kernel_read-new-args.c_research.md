# Research: sources/systemtap/runtime/linux/autoconf-kernel_read-new-args.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-kernel_read-new-args.c`
Purpose: checks for the newer `kernel_read(struct file *, void *, size_t, loff_t *)` API. Key symbols/deps: wrapper `foo(...)`, `<linux/fs.h>`. Integration/risk/study: build-time selector for runtime file-reading helpers; comment records the old `int/char*/offset-first` form.
