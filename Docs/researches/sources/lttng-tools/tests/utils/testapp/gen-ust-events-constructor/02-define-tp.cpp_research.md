# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-define-tp.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-define-tp.cpp`
Purpose: C++ version of the same-unit provider-definition test, adding global `Obj` instances on both sides of `TRACEPOINT_DEFINE`.

Important symbols/configuration: `Obj g_obj_same_unit_before_define`, `Obj g_obj_same_unit_after_define`, helper-call constructors/destructors before define, direct tracepoint constructors/destructors after define.

Dependencies/integration: depends on `obj.h` and `tp.h`; tests C++ object construction/destruction around provider-definition placement.

Risks: same static initialization/destruction ordering concerns as the other C++ constructor tests.

Study notes: useful for studying how tracepoint registration interacts with C++ TU initialization phases.
