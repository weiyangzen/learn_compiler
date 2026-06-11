# Research: sources/lttng-modules/src/lib/prio_heap/lttng_prio_heap.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/prio_heap/lttng_prio_heap.c`
Purpose: pointer-based max-heap implementation used by channel iteration/fusion merge. Important symbols: `lttng_heap_init/free/insert/remove/replace_max/cherrypick`, with internal `heap_grow`, `heapify`, and optional `lttng_check_heap()` debug validation. Dependencies/integration: depends on `lttng/prio_heap.h` and `wrapper/vmalloc.h`; ring buffer iterator uses it to select lowest timestamp via an inverted comparator. Risks/study notes: `lttng_heap_replace_max()` assumes prior growth succeeded when len was zero, and removal/cherrypick rely on heapify-down only, which is correct because replacement uses last element.
