# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.hpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-clock-class.hpp`
Purpose: declaration of the UST-specific `clock_class` subclass.

Important symbols/configuration: single public constructor `clock_class()` inheriting `trace::clock_class`.

Dependencies/integration: thin interface layer between generic trace clock modeling and UST-specific sampling logic in `ust-clock-class.cpp`.

Risks: none in the header itself.

Study notes: this file exists mainly to keep UST clock acquisition separate from generic trace metadata types.
