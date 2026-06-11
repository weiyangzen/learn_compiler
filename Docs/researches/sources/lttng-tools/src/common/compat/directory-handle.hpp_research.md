# Research: sources/lttng-tools/src/common/compat/directory-handle.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/directory-handle.hpp`
- Purpose: public API and type definitions for the directory-handle abstraction.
- Important symbols: `struct lttng_directory_handle` variant under `HAVE_DIRFD`, refcounted lifecycle APIs, create/open/unlink/rename/rmdir/stat helpers, recursive-remove flags enum.
- Dependencies/integration: used wherever code wants race-reduced, handle-relative filesystem access and optional credential switching.
- Risks/study notes: API docs explicitly separate “create directory” from “create handle” because races still exist; caller owns references via `get/put`; some semantics differ depending on fd-backed vs path-backed build.
