# Research: sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci_single_task.h

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci_single_task.h`
Purpose: single-task-style emulation of legacy TBB continuation/recycling patterns using one reusable task object plus child allocation. Important symbols: `serial_fib_1`, `single_fib_task`, internal `state { compute, sum }`, `compute_impl()`, `recycle_as_continuation()`, `allocate_child_and_increment`, test-only `num_recycles`. Dependencies/integration: built on `task_emulation_layer.h`; `fibonacci_single_task()` roots execution in a `tbb::task_group`. Risks/study notes: header defines non-`inline` functions, so ODR would matter if included in multiple TUs; result storage uses `int` even though public benchmark prints `unsigned long`; recycling/testing path intentionally mutates control flow to exercise emulation semantics.
