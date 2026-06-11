# Research: sources/mold/third-party/tbb/include/oneapi/tbb/queuing_mutex.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/queuing_mutex.h`
Implements a fair FIFO mutex with per-thread local spinning. Main API is `queuing_mutex` and nested `scoped_lock`; state is an atomic tail pointer and per-lock-node `m_next`/`m_going`. Depends on mutex helpers, assertions, spin-wait utilities, and profiling notifications. Integration role: scalable lock alternative to simple spinning, useful when fairness matters more than minimal overhead. Risks/study notes: correctness depends on publishing lock-node fields before enqueue, release/acquire edges on `m_next` and `m_going`, and destruction is unchecked beyond ordinary usage discipline.
