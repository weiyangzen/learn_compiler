# Research: sources/lttng-ust/include/lttng/ust-cancelstate.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-cancelstate.h`
Purpose: minimal public API for temporarily disabling thread cancellation. It only declares `lttng_ust_cancelstate_disable_push()` and `_pop()`. Integration role is likely guarding cancellation-sensitive internal regions; study note: this header is intentionally thin and exposes no policy or ownership details.
