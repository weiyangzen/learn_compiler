# Research: sources/lttng-tools/src/common/fs-utils.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/fs-utils.cpp`
- Purpose: detects whether a filesystem supports Linux `MADV_REMOVE`, memoizing the result per path or default shm filesystem.
- Important symbols/config: Linux-only helper `fd_supports_madv_remove`, public `lttng::utils::fs_supports_madv_remove(const char *shm_path) noexcept`, static caches guarded by `std::mutex`, and test filename `DEFAULT_MADV_REMOVE_TEST_FILENAME`.
- Dependencies/integration/risks: depends on directory-handle helpers, `shm_open`, `mmap`, `madvise`, and logging. Integration role is feature probing for storage strategies. Risk: cache can become stale across remounts, which the file documents explicitly.
