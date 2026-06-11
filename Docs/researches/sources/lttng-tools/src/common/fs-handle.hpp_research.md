# Research: sources/lttng-tools/src/common/fs-handle.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/fs-handle.hpp`
- Purpose: public API for `fs_handle` consumers.
- Important symbols/config: documents borrowing semantics for `get_fd`/`put_fd`, deferred unlink semantics, and close behavior. Declares small POSIX-like helper functions.
- Dependencies/integration/risks: higher-level code such as trace chunk and index file handling should use this instead of direct `open`/`close`. Important operational risk is holding borrowed fds too long, which the comments explicitly forbid when fd-tracking is active.
