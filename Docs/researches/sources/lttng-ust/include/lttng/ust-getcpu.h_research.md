# Research: sources/lttng-ust/include/lttng/ust-getcpu.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-getcpu.h`
Purpose: override hook for CPU detection. It exposes only `lttng_ust_getcpu_override(int (*getcpu)(void))`. Integration role is letting clients replace the CPU-number source used by tracing code; study note: this header shows a global setter only, so override scope and synchronization are implementation concerns elsewhere.
