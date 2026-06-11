# Research: sources/lttng-tools/src/common/compat/directory-handle.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/directory-handle.cpp`
- Purpose: cross-platform directory-handle abstraction that normalizes path-relative filesystem operations, with separate implementations for `*at()`/dirfd-capable platforms and path-string fallback platforms.
- Important symbols: creation/copy/refcount/release helpers, `lttng_directory_handle_*` file and directory operations, recursive mkdir/rmdir helpers, `create_directory_check_exists()`, `remove_directory_recursive()`, `run_as_*` delegation.
- Dependencies/integration: relies on credentials/run-as helpers, URCU refcounting, dynamic arrays/buffers, platform macros (`HAVE_DIRFD`), and many POSIX filesystem APIs.
- Risks/study notes: this is security/robustness-sensitive code; it explicitly blocks `/../` during recursive mkdir, works around NFS `mkdir` behavior by `stat`-before-`mkdir`, and has two distinct codepaths whose semantics should be compared carefully. In the fallback branch, the visible `sprintf(new_handle->base_path, ...)` before `new_handle` assignment looks suspicious and worth targeted review.
