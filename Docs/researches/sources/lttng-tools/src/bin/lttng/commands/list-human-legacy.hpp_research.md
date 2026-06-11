# Research: sources/lttng-tools/src/bin/lttng/commands/list-human-legacy.hpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-human-legacy.hpp`
- Purpose: declares the legacy human-readable list backend.
- Important symbols/configuration: single exported function `list_human_legacy(const list_cmd_config& config)`.
- Dependencies: `list-common.hpp` for the shared config type.
- Integration role: small interface boundary between list command orchestration and the legacy text renderer implementation.
- Risks: none visible beyond normal header coupling; include guard uses `_LTTNG_LIST_HUMAN_LEGACY_HPP`, which is reserved-identifier style but consistent with existing codebase conventions here.
- Study notes: this file is just the backend declaration; all behavior lives in `list-human-legacy.cpp`.
