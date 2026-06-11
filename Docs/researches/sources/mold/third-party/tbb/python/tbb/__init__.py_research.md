# Research: sources/mold/third-party/tbb/python/tbb/__init__.py

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/tbb/__init__.py`
- Purpose: primary Python package module, exposing the SWIG API and a TBB-backed pool/monkey-patching runtime with optional Linux IPC coordination.
- Important symbols/configuration: globals `is_active`, `ipc_enabled`, `libirml="libirml.so.1"`, `Monkey` context manager, process-pool worker shims, `_main`, semaphore setup/cleanup helpers.
- Dependencies/integration role: imports `.api` and `.pool`, rewires `multiprocessing.pool.Pool`/`ThreadPool`, sets `MKL_THREADING_LAYER` and `NUMBA_THREADING_LAYER` to `TBB`, optionally loads `libirml` via `ctypes`.
- Risks/study notes: global monkey-patching is process-wide and explicitly non-nestable; Linux IPC mode depends on the auxiliary `irml` library and environment variables; Windows DLL path logic assumes a site-packages layout.
