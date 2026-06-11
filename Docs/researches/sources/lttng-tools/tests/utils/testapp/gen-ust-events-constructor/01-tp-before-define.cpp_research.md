# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/01-tp-before-define.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/01-tp-before-define.cpp`
Purpose: C++ counterpart to the previous file, combining constructor/destructor tracepoints with a global object instance before provider definition in another TU.

Important symbols/configuration: constructor/destructor tracepoint calls plus `Obj g_obj_across_units_before_define(...)`.

Dependencies/integration: depends on `obj.h` and `tp.h`; helps test interactions between static object lifetime hooks and tracepoint availability.

Risks: static initialization order across units is inherently subtle.

Study notes: compares C++ global-object-triggered behavior against plain constructor attributes.
