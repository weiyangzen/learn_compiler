# Research: sources/mold/third-party/tbb/cmake/resumable_tasks.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/resumable_tasks.cmake`
UNIX-only compile-time probe for `getcontext` in `ucontext.h`, suppressing deprecation warnings and adding `_XOPEN_SOURCE` on Apple. If absent, it sets `TBB_RESUMABLE_TASKS_USE_THREADS` to force a thread-based fallback. Its role is feature selection for resumable tasks; the probe is intentionally narrow.
