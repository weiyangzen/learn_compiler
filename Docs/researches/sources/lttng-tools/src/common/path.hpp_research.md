# Research: sources/lttng-tools/src/common/path.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/path.hpp`
- Purpose: small declaration header for the path-expansion helpers implemented in `path.cpp`.
- Important symbols: `utils_expand_path()`, `utils_expand_path_keep_symlink()`, `utils_partial_realpath()`.
- Dependencies: none beyond C declarations.
- Integration role: common filesystem utility surface used by other subsystems without exposing the normalization internals.
- Risks/study notes: all functions return newly allocated `char *`, so ownership is manual and leak-prone if callers are careless.
