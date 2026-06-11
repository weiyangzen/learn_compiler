# Research: sources/mold/third-party/tbb/test/tbb/test_buffer_node.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_buffer_node.cpp`
Purpose: broad regression suite for `buffer_node`, covering reservation (`try_reserve`/`try_release`/`try_consume`), serial and parallel put/get behavior, chaining, copy construction, follows/precedes APIs, deduction guides, and preview `try_put_and_wait`. Important symbols are `parallel_puts`, `parallel_gets`, `parallel_put_get`, `touches`, `test_serial`, `test_parallel`, and the imported try_put_and_wait helpers.
Dependencies/integration: uses public flow-graph headers, internal predecessor registration helpers from `detail::d2`, and `test_buffering_try_put_and_wait.h`; execution is staged inside constrained arenas to shape scheduling. Risks/study notes: the tests assume LIFO/FIFO distinctions depending on access path (`try_get` vs reserve/pull through successors), making this file a good map of subtle `buffer_node` semantics; it is also highly concurrency-sensitive.
