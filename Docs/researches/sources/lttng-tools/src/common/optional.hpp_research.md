# Research: sources/lttng-tools/src/common/optional.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/optional.hpp`
- Purpose: macro/template facility for “optional value” fields, especially in packed communication structs where sentinel values are undesirable or unsafe.
- Important symbols: `LTTNG_OPTIONAL(type)`, `LTTNG_OPTIONAL_COMM`, `LTTNG_OPTIONAL_INIT_*`, `LTTNG_OPTIONAL_SET`, `LTTNG_OPTIONAL_UNSET`, `LTTNG_OPTIONAL_GET`, `LTTNG_OPTIONAL_GET_PTR`, and the packed-safe helper templates in `namespace details`.
- Dependencies: `common/macros.hpp`, `<utility>`, `<stdint.h>`, plus `memcpy`/`memset` assumptions via transitive includes.
- Integration role: standardizes optional-field layout across in-memory code and IPC structs; multiple protocol structs in the repo depend on its exact field order (`is_set` at offset 0).
- Risks/study notes: the implementation is carefully written around packed/unaligned access using `memcpy`, which is the key design point; pointer-return helpers still expose the underlying member address directly, so callers must remain careful with packed storage; any layout change would be ABI-breaking for communication structs.
