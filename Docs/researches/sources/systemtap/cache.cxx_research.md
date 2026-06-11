# Research: sources/systemtap/cache.cxx

Source group: `group-007645-5248e495df79`
Grouped report: `Docs/researches/groups/group-007645-5248e495df79_research.md`

## `sources/systemtap/cache.cxx`
- Purpose: manages SystemTap’s on-disk script/build cache: storing compiled modules and generated sources, reusing cached artifacts, and cleaning old entries under size/interval policies.
- Important symbols:
  - Cache population/reuse: `add_script_to_cache`, `get_script_from_cache`, `add_stapconf_to_cache`, `get_stapconf_from_cache`.
  - Maintenance: `clean_cache`.
  - Internal grouping/eviction model: `cache_ent_info` with `paths`, aggregate `size`, newest `mtime`, ordering operator, and `unlink()`.
- Cache behavior:
  - A cached script consists of the built module (`.ko`/`.so`), optionally its signature, and a sibling generated C source file.
  - `stapconf` headers are cached separately.
  - Cache cleaning is governed by two control files in `cache_path`: `cache_mb_limit` and `cache_clean_interval_s`, with defaults created on demand.
  - Cleaning groups files by a regex key matching `([[:xdigit:]]{32}_[[:digit:]]+)`, computes aggregate size/mtime per group, sorts oldest-first, and unlinks groups until under the size limit.
- Dependencies and integration role:
  - Uses `systemtap_session` paths/verbosity/cache flags and generic file helpers like `copy_file`, `get_file_size`, `file_exists`.
  - Emits probe instrumentation macros (`PROBE*`) around cache events, so cache activity is observability-relevant.
- Risks and visible sharp edges:
  - If a cached module exists but the cached C file is missing, `get_script_from_cache` deletes the module cache entry immediately.
  - Grouping is filename-pattern-based, so naming conventions are part of cache correctness.
  - `clean_cache` uses control-file `mtime` as the last-clean timestamp via `utime`; manual edits to the file can alter cleanup scheduling.
  - Error handling is partial: some copy failures only disable cache reuse for that artifact and intentionally proceed.
- Study notes:
  - The eviction policy is LRU-like but based on newest mtime across grouped paths, then size/path tie-breakers.
  - The cache format is simple file co-location rather than an index database; understanding path naming is enough to follow reuse and cleanup.
