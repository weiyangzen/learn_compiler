# Research: sources/lttng-tools/src/common/runas.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/runas.hpp`
- Purpose: public declaration header for the run-as helper API and optional post-fork cleanup callback.
- Important symbols: `post_fork_cleanup_cb`, filesystem wrappers (`run_as_mkdir*`, `run_as_open*`, `run_as_unlink*`, `run_as_rmdir*`, `run_as_rename*`), ELF/filter helpers, and worker lifecycle functions.
- Dependencies: `common/macros.hpp`, sessiond comm declarations, POSIX integer/type headers.
- Integration role: narrow public surface used by higher-level daemons/components that need credential-shifted operations.
- Risks/study notes: behavior depends on whether the worker model is enabled (`LTTNG_DEBUG_NOCLONE` changes that in the implementation); output conventions follow the underlying syscalls closely, including `errno` propagation.
