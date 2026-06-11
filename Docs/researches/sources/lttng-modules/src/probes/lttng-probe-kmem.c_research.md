# Research: sources/lttng-modules/src/probes/lttng-probe-kmem.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-kmem.c`
KMEM tracepoint probe module. Includes `wrapper/page_alloc.h` before `trace/events/kmem.h` because the wrapper overrides kernel helpers used in KMEM trace schemas.

Dependencies and integration:
Built only when internal `mm/slab.h` availability checks pass in `Kbuild`.

Risks/study notes:
Ordering of includes matters here; breaking it would likely produce wrong prototypes/macros. This file depends on wrapper symbol resolution from `wrapper/page_alloc.c`.
