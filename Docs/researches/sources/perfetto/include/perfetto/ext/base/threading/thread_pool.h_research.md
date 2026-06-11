# Research: sources/perfetto/include/perfetto/ext/base/threading/thread_pool.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/threading/thread_pool.h`
Purpose: fixed-size FIFO thread pool for CPU-bound work. Important symbols: `ThreadPool`, constructor with thread count, `PostTask`, `RunThreadLoop`, internal `pending_tasks_`, `thread_waiter_`, and `quit_`. Dependencies/integration: uses mutex/condition variable plus thread annotations. Risks/study: comments explicitly say it is unsuitable for long-blocking IO tasks because blocked workers can starve the queue.
