# Research: sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci_two_tasks.h

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/fibonacci_two_tasks.h`
Purpose: two-task continuation-passing Fibonacci variant, closer to classic spawn-left/recycle-right structure. Important symbols: `serial_fib`, `fib_continuation` aggregating `x + y`, `fib_computation::execute()` allocating continuation with refcount 2, spawning one child and recycling itself as the other child. Dependencies/integration: also depends on `task_emulation_layer.h`; `fibonacci_two_tasks()` starts from a stack-based root task via `create_root_task`. Risks/study notes: same ODR/header-function issue; arithmetic is `int` internally; studying this file alongside `task_emulation_layer.h` is the clearest way to see how continuation and recycle semantics were mapped onto `task_group`.
