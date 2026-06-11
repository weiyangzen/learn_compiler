# Research: sources/systemtap/tapset-debuginfod.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-debuginfod.cxx`
- Purpose: adds `debuginfod...process(...)` probe-point expansion by querying debuginfod metadata and converting archive/process globs into build-id-based process probes.
- Important symbols/config:
  - Entire feature is gated by `HAVE_LIBDEBUGINFOD && HAVE_JSON_C && METADATA_QUERY_ENABLED`.
  - `get_buildids()` queries debuginfod metadata with `"glob"` + process path, filters JSON results, validates build IDs, optionally filters by archive basename via `fnmatch`, and prefetches executable/debuginfo via `debuginfod-find`.
  - `debuginfod_builder::build()` rewrites the head of the probe point into concrete `process("buildid")...` probes, optionally inserting an intermediate probe if glob expansion changed archive/process names.
- Dependencies:
  - libdebuginfod, json-c, helper functions like `is_build_id`, `stap_spawn_piped`, `stap_waitpid`, `derive_probes`.
  - Translator/session infrastructure for creating derived probes.
- Integration role:
  - Lets higher-level tapset syntax target binaries discoverable through debuginfod rather than only local file paths.
  - `build_with_suffix()` reconstructs the head parameter map when suffix matching routed here through parser binding.
- Risks:
  - Metadata fetch failures are turned into semantic errors, so probe derivation depends on online/service availability.
  - JSON validation is selective; unexpected schema changes could silently discard entries.
  - The helper spawns two background downloads per build ID, which can be expensive for large result sets.
- Study notes:
  - The key concept is that this builder is not a runtime probe type; it is an elaboration-time resolver into ordinary `process(buildid)` probes.
  - Archive filtering compares against basename only, matching the comment’s documented behavior.
