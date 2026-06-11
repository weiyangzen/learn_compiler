# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-tp-after-define.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/03-tp-after-define.cpp`
Purpose: C++ counterpart for across-unit-after-define constructor/destructor tracepoint behavior.

Important symbols/configuration: constructor/destructor tracepoint calls plus `Obj g_obj_across_units_after_define(...)`.

Dependencies/integration: works with the provider-definition TU and shared `tp.h`/`obj.h`.

Risks: same static lifetime ordering caveats.

Study notes: keeps the C++ test matrix symmetrical with the C matrix.
