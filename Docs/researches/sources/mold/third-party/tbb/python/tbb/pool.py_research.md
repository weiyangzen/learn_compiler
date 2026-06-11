# Research: sources/mold/third-party/tbb/python/tbb/pool.py

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/tbb/pool.py`
- Purpose: implements a `multiprocessing.Pool`-like API on top of TBB `task_group`s and the Python binding.
- Important symbols/configuration: `Pool`, `Job`, `JobSequence`, `ApplyResult`, `OrderedResultCollector`, `UnorderedResultCollector`, `TimeoutError`.
- Dependencies/integration role: uses `.api` primitives like `task_group` and `default_num_threads`; `Monkey` swaps this in as `ThreadPool`, and optionally process-pool wrappers in `__init__.py` coordinate with it.
- Risks/study notes: task submission and closure checks are mostly lock-free/assert-based; async map eagerly materializes job sequences, which can be memory-heavy; API uses older `threading` names like `isSet`/`notifyAll`.
