# Research: sources/lttng-tools/src/common/compat/errno.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/errno.hpp`
- Purpose: fills in missing errno constants on some platforms.
- Important symbols: `#define ENODATA ENOATTR` when unavailable.
- Dependencies/integration: included by other compat headers needing a portable “no data” errno.
- Risks/study notes: semantic equivalence of `ENOATTR` and `ENODATA` is platform-convenience, not universal POSIX identity.
