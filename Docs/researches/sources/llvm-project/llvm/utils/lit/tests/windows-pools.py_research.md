# Research: sources/llvm-project/llvm/utils/lit/tests/windows-pools.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/windows-pools.py`
- Purpose: regression test for lit’s Windows worker-pool sharding logic.
- Important symbols/config: synthesizes 20 `.txt` tests plus a minimal `lit.cfg`; environment variable `LIT_WINDOWS_MAX_WORKERS_PER_POOL` and `-j` drive expected pool counts and worker distributions.
- Dependencies: `%{python}` to generate files, `%{lit}`, `FileCheck`, environment injection via `env`.
- Integration role: validates scheduler output such as `Using 2 pools balancing 20 workers total distributed as [10, 10]`, which documents Windows-specific process scaling.
- Risks: output-string coupling; assumes lit reports pool distribution text only when multiple pools are used.
- Study notes: covers capped-by-test-count, uneven balancing, and single-pool/no-distribution-report cases.
