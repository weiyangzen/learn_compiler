# Research: sources/lttng-tools/src/common/shm.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/shm.hpp`
Minimal public header exposing `shm_ust_get_mmap()` and `shm_create_anonymous()`. Integration role is simply to share the shm utilities with other common/sessiond/UST-facing code; study note: semantics such as mmap size, ownership, and file-vs-shm behavior are only documented in the implementation.
