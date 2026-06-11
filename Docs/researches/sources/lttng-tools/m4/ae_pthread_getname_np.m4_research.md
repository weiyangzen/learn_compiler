# Research: sources/lttng-tools/m4/ae_pthread_getname_np.m4

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/m4/ae_pthread_getname_np.m4`
Autoconf feature-detection macro for non-portable pthread naming getters across libc/platform variants. It requires `AX_PTHREAD`, temporarily augments flags/libs, and tests three signatures: `pthread_getname_np(pthread_t, char*, size_t)`, `pthread_getname_np(char*, size_t)`, and FreeBSD’s `pthread_get_name_np(...)`, defining matching `HAVE_*` macros. Integration role is portability scaffolding for runtime thread-name inspection code. Risk is signature drift across OS versions, which this macro explicitly manages.
