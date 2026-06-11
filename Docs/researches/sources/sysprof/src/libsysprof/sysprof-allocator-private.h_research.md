# Research: sources/sysprof/src/libsysprof/sysprof-allocator-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-allocator-private.h`
- Purpose: private arena-style allocator API for internal transient objects and deduplicated C strings.
- Important symbols/config: `alloc()`, `alloc0()`, `dup()`, `cstring()`, `cstring_range()`; refcounted via `g_atomic_rc_box`.
- Dependencies/integration: used heavily by callgraph/descendants code for node allocation without per-object frees.
- Risks/study notes: API assumes allocation never fails in normal paths and returns raw pointers with arena lifetime, not individual ownership.
