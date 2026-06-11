# Research: sources/lttng-tools/src/common/fd-tracker/utils.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/utils.cpp`
Implements higher-level fd-tracker utility adapters for pipes, directory handles, and plain close callbacks. Important symbols are `fd_tracker_util_close_fd`, `fd_tracker_util_pipe_open_cloexec`, `fd_tracker_util_pipe_close`, `fd_tracker_create_directory_handle`, and `fd_tracker_create_directory_handle_from_handle`, plus the internal callbacks for opening/closing pipe and directory-handle resources. Dependencies include the fd-tracker API, directory-handle API, generic utilities for pipes, and `asprintf`/`getcwd`. Integration role: this file turns common OS resources into tracker-managed unsuspendable fds with readable names for debugging. Risks/study notes: directory-handle creation has a special `ENOTSUP` escape when the handle abstraction does not actually use an fd; that behavior is intentional but non-obvious.
