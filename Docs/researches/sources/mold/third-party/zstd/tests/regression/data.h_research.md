# Research: sources/mold/third-party/zstd/tests/regression/data.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/data.h`
Purpose: declares the dataset model, cache lifecycle, and in-memory buffer helpers.

- `data_type_t` distinguishes single-file `.zst` resources from directory `.tar.zst` resources.
- `data_resource_t` tracks source URL, expected `xxhash64`, and derived local `path`; `data_t` couples main data plus an optional dictionary.
- Public lifecycle is `data_init()` / `data_finish()`. Public data access is via `data`, `data_has_dict()`, `data_buffer_*`, and `data_buffers_*`.
- Integration role: shared data-plane API for the regression runner and compression methods.
- Risks: `data_buffers_t` exposes `const* buffers`, but ownership remains manual and easy to misuse; the implementation currently leaks nested buffers.
- Study notes: the API is intentionally narrow: tests consume already-prepared local files and do not need to know about download mechanics.
