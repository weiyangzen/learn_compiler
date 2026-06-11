# Research: sources/lttng-tools/src/common/compat/dirent.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/dirent.hpp`
- Purpose: tiny compatibility wrapper to get a directory stream’s underlying fd.
- Important symbols: `lttng_dirfd(DIR *)`, fallback access to `dir->dd_fd` or `dir->d_fd`.
- Dependencies/integration: abstracts platform struct layout differences for code that needs a dirfd-like value.
- Risks/study notes: fallback branches depend on non-portable `DIR` internals and compile-time macros selecting the correct field.
