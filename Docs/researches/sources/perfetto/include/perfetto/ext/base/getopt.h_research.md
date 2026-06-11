# Research: sources/perfetto/include/perfetto/ext/base/getopt.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/getopt.h`
Purpose: portability shim so call sites include one getopt header regardless of platform. Important symbols/config: on Windows it re-exports names from `getopt_compat.h` into the global namespace; elsewhere it exports the system `<getopt.h>`. Integration role: keeps CLI code platform-agnostic while hiding Windows compatibility details. Risk: behavior differences still exist because Windows compatibility only implements the Perfetto-used subset.
