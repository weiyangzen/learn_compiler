# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/main.cpp`
**Purpose:** shared-library counterpart to `main-a.cpp`. **Key symbols:** constructor/destructor hooks using `tp_so_c`, global `Objso g_objso_shared_library`, local `Obj`/`Objso`, and `tracepoint(tp, main)`. **Deps/integration:** relies on `tp-so.h`, `tp-so_c.h`, `tp.h`, and `obj.h`, specifically testing probe/provider resolution from shared objects. **Risks/study:** compares shared-object registration behavior against static archive behavior; good entry point for shared-provider lifecycle analysis.
