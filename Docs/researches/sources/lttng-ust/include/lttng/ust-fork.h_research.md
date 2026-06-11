# Research: sources/lttng-ust/include/lttng/ust-fork.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-fork.h`
Purpose: public lifecycle hooks around `fork` and namespace/identity changes. Important symbols are `lttng_ust_before_fork`, parent/child `after_fork`, and post-`setns`/`unshare`/UID/GID mutation hooks. Integration role is keeping tracer state consistent across process-environment transitions; risk is that missing these calls in embedding code can leave tracing state stale.
