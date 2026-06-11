# Research: sources/sysprof/src/libsysprof-capture/sysprof-macros-internal.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-macros-internal.h`
- Purpose: internal convenience macros and byte-order compatibility shims.
- Important symbols/configuration: `sysprof_assert_not_reached()`, `SYSPROF_N_ELEMENTS()`, `sysprof_steal_pointer()`, `sysprof_clear_pointer()`, `sysprof_strdup()`, Apple definitions for `bswap_*`, `htole32`, and byte-order macros.
- Dependencies/integration: included across implementation files; complements the public macro header with non-API helpers.
- Risks/study notes: `sysprof_assert_not_reached()` expands to `assert(false)` but this header itself does not include `<assert.h>` or `<stdbool.h>`, so it relies on includers already having them. `sysprof_steal_pointer()` is GCC-extension based.
