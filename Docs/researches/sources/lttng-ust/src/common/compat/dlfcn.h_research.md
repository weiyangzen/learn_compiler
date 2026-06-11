# Research: sources/lttng-ust/src/common/compat/dlfcn.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/compat/dlfcn.h`
Purpose: glibc-specific workaround header for incorrect `leaf` annotations on dynamic loader APIs. It temporarily renames `dlopen`/`dlclose`/`dlsym`/`dlerror`/GNU extensions while including `<dlfcn.h>`, then redeclares them without the problematic attributes. Integration role is protecting optimizer assumptions in code that calls into the loader. Risk: must be included before the system `dlfcn.h`, enforced by a preprocessor error.
