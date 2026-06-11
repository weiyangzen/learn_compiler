# Research: sources/lttng-tools/src/common/fs-utils.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/fs-utils.hpp`
- Purpose: declares the MADV_REMOVE capability probe utility.
- Important symbols/config: single API `lttng::utils::fs_supports_madv_remove(const char *shm_path = nullptr) noexcept`.
- Dependencies/integration/risks: thin header; behavior is platform-dependent and always false on non-Linux in the visible implementation.
