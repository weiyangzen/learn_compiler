# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/obj-a.h`
**Purpose:** declarations for two simple RAII test structs used to trigger constructor/destructor tracepoints. **Key symbols:** `struct Obj` and `struct Obja`, each storing `const char *msg`. **Deps/integration:** paired with `obj-a.cpp` and consumed by archive-mode tests. **Risks/study:** interface is intentionally minimal; lifetime semantics matter more than data structure complexity.
