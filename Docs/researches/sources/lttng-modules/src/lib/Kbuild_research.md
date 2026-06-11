# Research: sources/lttng-modules/src/lib/Kbuild

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/Kbuild`
Purpose: build manifest for reusable LTTng libraries. Important configuration: builds `lttng-lib-ring-buffer` from backend/frontend/iterator/VFS/mmap/splice/prio-heap objects and `lttng-counter` from `counter/counter.o`, inheriting common flags and include path from top-level build files. Dependencies/integration: packages the reusable data-path libraries consumed by tracer/client modules. Risks/study notes: object grouping shows ring buffer and counter are distinct link units with exported symbols, which matters for ABI and module dependency analysis.
