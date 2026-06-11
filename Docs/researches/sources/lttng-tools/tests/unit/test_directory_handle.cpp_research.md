# Research: sources/lttng-tools/tests/unit/test_directory_handle.cpp

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/test_directory_handle.cpp`
Purpose: unit test for recursive subdirectory removal behavior under `FAIL_NON_EMPTY` and `SKIP_NON_EMPTY` flags. It builds a nested tree plus a file, then verifies both failure/skip behavior and successful cleanup after file removal.
Study notes: important helpers are `create_non_empty_hierarchy_with_root()`, `remove_file_from_hierarchy()`, and `lttng_directory_handle_remove_subdirectory_recursive()`. Risks are filesystem/permission dependence on `/tmp` semantics and the test’s reliance on `errno == ENOENT` after `stat()` failures.
