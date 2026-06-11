# Research: sources/lttng-tools/src/common/lockfile.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lockfile.hpp`
- Purpose: declares `utils_create_lock_file` and documents cross-platform locking semantics.
- Important symbols: single public API `int utils_create_lock_file(const char *filepath);`.
- Dependencies/integration: paired directly with `lockfile.cpp`; the header-level comment is important because caller correctness depends on keeping the returned fd alive.
- Risks/study notes: no RAII wrapper is provided here, so misuse by closing or duplicating descriptors is a caller concern.
