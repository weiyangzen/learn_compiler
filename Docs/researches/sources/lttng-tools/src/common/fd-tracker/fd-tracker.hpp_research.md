# Research: sources/lttng-tools/src/common/fd-tracker/fd-tracker.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/fd-tracker.hpp`
Declares the fd-tracker API, split between suspendable filesystem handles and unsuspendable fd callbacks. Important surface area includes `fd_tracker_create/destroy`, `fd_tracker_open_fs_handle`, `fd_tracker_open_unsuspendable_fd`, `fd_tracker_close_unsuspendable_fd`, and `fd_tracker_log`, plus the `fd_open_cb`/`fd_close_cb` callback typedefs. Dependencies are `directory-handle`, `macros.hpp`, and basic POSIX integer/types headers. Integration role: this header defines the public contract for bounded-fd management across the codebase. Study note: the comments are important here because callback behavior is constrained to avoid tracker reentry and deadlock.
