# Research: sources/mold/third-party/tbb/examples/graph/cholesky/cholesky.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/cholesky/cholesky.cpp`
- Purpose: benchmark and validate several Cholesky factorization implementations over a positive-definite matrix: plain MKL `dpotrf`, tiled Crout-style factorization, and two TBB flow-graph formulations (`join` and explicit dependency graph).
- Important symbols: global CLI/config state (`g_n`, `g_b`, `g_num_trials`, `g_alg_name`, `g_num_tbb_threads`, `g_benchmark_run`); `create_tile_array`/`collapse_tile_array` convert dense storage to `b x b` tiles; abstract `algorithm` wraps timing, optional validation, and output writing; `call_dpotf2`, `call_dtrsm`, `call_dsyr2k` are the tile kernels.
- Flow-graph specifics: `algorithm_join` uses `multifunction_node`, tag-matching `join_node`, and a compact `tag_t` union carrying `(k,j,i)` indices in bytes; `algorithm_depend` materializes the dependency DAG with `continue_node`s and `make_edge` calls matching the tiled Cholesky schedule.
- Dependencies/integration: relies on MKL BLAS/LAPACK (`dpotrf`, `dpotf2`, `dtrsm`, `dsyrk`, `dgemm`), TBB flow graph/timing/global control, and `matrix_init`/`matrix_write` from `init.cpp`; `main` parses CLI, constrains TBB parallelism, dispatches selected algorithm(s), and optionally emits factor/output files.
- Risks/study notes: `tag_t` only stores indices byte-wise, hence the enforced `n/b <= 256`; MKL `info` results are ignored everywhere, so factorization failures are not surfaced directly; validation tolerance is very loose (`10%` of element magnitude); `algorithm` mutates the copied result during validation by zeroing the upper triangle before recomputing `L*L^T`.
