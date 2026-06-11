# Research: sources/llvm-project/llvm/utils/lit/lit/run.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/run.py`
Parallel execution scheduler. `Run.execute()` sets a global deadline, spins one or more `multiprocessing.Pool`s (with a Windows worker-cap workaround), dispatches tests to `lit.worker.execute`, enforces max failures/global timeout, and marks untouched tests as skipped. Risks: pool splitting changes completion order assumptions, semaphore-based parallelism groups are external config contracts, and `_wait_for()` updates local tests in submission order rather than callback order.
