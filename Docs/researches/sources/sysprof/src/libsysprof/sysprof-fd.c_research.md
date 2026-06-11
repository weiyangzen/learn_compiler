# Research: sources/sysprof/src/libsysprof/sysprof-fd.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-fd.c`
- Purpose: implementation of the boxed FD wrapper.
- Key symbols: underlying representation is just heap-allocated `int`; `sysprof_fd_steal()` uses `g_steal_fd`; `sysprof_fd_dup()` duplicates via `dup()` and stores a copied integer; `G_DEFINE_BOXED_TYPE`.
- Dependencies/integration: requires POSIX `dup`/`close`; suitable for GLib boxed transport.
- Risks/study notes: `dup()` failure returns `NULL` only when original fd is `-1`; no explicit handling for `dup()` returning `-1` after a valid source fd, so callers may receive a boxed invalid fd if the system call fails.
