# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-ns.cpp`
**Purpose:** test app that emits one group of namespace events, calls `unshare()`, then emits another group from the new namespace, with file-based synchronization hooks. **Key symbols/config:** `opts[]` parsed by `popt`, `get_ns_inum`, `unshare_and_emit_events`, per-namespace `CLONE_NEW*` fallbacks, and sync-path globals like `after_unshare_touch_file_path`. **Deps/integration:** uses `signal-helper.hpp`, `utils.h`, `lttng_gettid()`, `TRACEPOINT_DEFINE` on `gen-ust-events-ns-tp.h`, and Linux namespace syscalls/filesystem layout. **Risks/study:** the fallback `/proc/self/task/...` path format looks inconsistent with the first `/proc/thread-self/ns/%s` path and hard-codes `/net`; also `snprintf(...) >= 0` ignores truncation, so namespace path handling is worth close review.
