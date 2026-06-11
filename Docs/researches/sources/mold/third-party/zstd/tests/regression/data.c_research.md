# Research: sources/mold/third-party/zstd/tests/regression/data.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/data.c`
Purpose: defines downloadable regression datasets, manages the cache, materializes file paths, and provides buffer-loading helpers used by tests.

- Declares four `data_t` fixtures: `silesia`, `silesia_tar`, `github`, `github_tar`. Each carries a release URL and expected `xxhash64`; GitHub variants also define a dictionary resource.
- `data_init()` is the main lifecycle entrypoint. It creates the cache directory, derives local paths, checks a `STAMP` file via `stamp_check()`, and otherwise downloads/extracts resources with libcurl piped through `zstd` and `tar`.
- Download integrity is verified with streaming xxHash in `curl_write()` and `curl_download_resource()`. `stamp_hash()` hashes the logical dataset manifest rather than URLs, so cache reuse follows names, hashes, dict hashes, and type.
- Buffer helpers include `data_buffer_read()`, `data_buffer_get_data()`, `data_buffer_get_dict()`, `data_buffers_get()`, and comparison/free helpers.
- Dependencies: libcurl, xxHash static API, zstd CLI, tar, local `mem.h`/`util.h`.
- Integration role: supplies the concrete corpus/dictionary inputs consumed by `method.c` and selected by `test.c`.
- Risks: memory ownership is weakly handled. `data_buffers_get()` allocates one `data_buffer_t` per file, but `data_buffers_free()` only frees the array, not each `buffer.data`; `method.c` also never frees the loaded buffers. Partial failure paths in `data_create_paths()` can also leak already-allocated path strings. External command use via `popen("zstd ... | tar ...")` assumes tool availability and shell-safe paths.
- Study notes: directory datasets are extracted and later enumerated file-by-file through `UTIL_createExpandedFNT()`, which is how directory-based regression coverage is implemented.
