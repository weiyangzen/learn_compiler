# Research: sources/lttng-tools/src/common/common.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/common.hpp`
- Purpose: umbrella header re-exporting core common-layer facilities.
- Important symbols: includes `error.hpp`, `macros.hpp`, `readwrite.hpp`, `runas.hpp`, `time.hpp`.
- Dependencies/integration: convenience include for legacy/common codepaths; no logic of its own.
- Risks/study notes: broad include can hide true dependencies and increase rebuild surface.
