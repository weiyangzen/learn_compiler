# Research: sources/lttng-tools/src/common/compat/paths.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/paths.hpp`
- Purpose: provides `_PATH_DEVNULL` even on systems lacking `<paths.h>`.
- Important symbols: `_PATH_DEVNULL`.
- Dependencies/integration: low-level portability include for code opening `/dev/null`.
- Risks/study notes: assumes Unix-like `/dev/null` fallback.
