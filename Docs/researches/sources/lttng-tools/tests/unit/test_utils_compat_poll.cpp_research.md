# Research: sources/lttng-tools/tests/unit/test_utils_compat_poll.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_utils_compat_poll.cpp`
- Purpose: tests the compatibility abstraction over poll/epoll APIs.
- Important symbols: `lttng_poll_create/add/del/mod/wait/reset/init`, `LTTNG_POLL_GETNB`, `LPOLLIN`, optional `HAVE_EPOLL` checks, exhaustive `test_active_set_combinations(8)`.
- Dependencies: compat poll header, dynamic pointer array, pipe/readwrite helpers, `fork`.
- Integration role: verifies the wrapper’s CRUD operations, wait semantics, macro surface, and correctness over all active/inactive subsets for eight FDs.
- Risks/study notes: the exhaustive combination test is valuable for readiness accounting. The child-process test exercises HUP/data behavior but depends on process scheduling and pipe semantics.
