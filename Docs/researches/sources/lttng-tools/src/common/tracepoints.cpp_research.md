# Research: sources/lttng-tools/src/common/tracepoints.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/tracepoints.cpp`
- Purpose: runtime discovery and `dlopen`/`dlclose` of tracepoint provider shared objects by basename.
- Important symbols: `split_paths()` parses colon-separated env vars; `get_tp_search_paths()` builds ordered unique search roots from `LTTNG_TP_PATH`, `LD_LIBRARY_PATH` with `/lttng` suffix, then `LTTNG_LIB_DIR`; `tracepoints_find_all()` filters existing regular files; `tracepoints_load()` tries each candidate with `RTLD_NOW`; `lttng::tracepoints::details::tracepoints_unload()` is the deleter hook.
- Dependencies: secure env access via `lttng_secure_getenv`, logging via `DBG_FMT`/`WARN_FMT`, ownership wrapper via `make_unique_wrapper`, POSIX `stat(2)`, `dlopen(3)`, `dlclose(3)`.
- Integration role: gives callers a RAII handle for optional provider modules without exposing manual `dlclose`.
- Risks: file test uses `statbuf.st_mode & S_IFREG` instead of `S_ISREG`, so type checking is looser than usual; symlink acceptance is claimed in logs/comments but `stat()` follows links rather than inspecting link type; final warning logs `dlerror()` after all attempts, which may be stale/null if no candidate paths existed.
- Study notes: search precedence is explicit and de-duplicated, so environment configuration directly controls provider resolution order.
